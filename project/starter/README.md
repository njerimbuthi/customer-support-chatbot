# Customer Support Chatbot — Beager Online Shop

## Overview

This project implements a customer support chatbot called Alice for Beager's fictional online shop. Alice handles three types of customer interactions: filing bug reports with full detail collection, answering platform questions from an embedded FAQ, and redirecting out-of-scope requests to a human support line. All routing and behavior is driven by a single system prompt. There are no separate classifiers or condition nodes.

## Architecture

The chatbot runs on Amazon Bedrock AgentCore's managed harness, which provides the agent loop, stateful sessions, and tool execution. The architecture has four components:

- **AgentCore Managed Harness** — Runs the chatbot using Amazon Nova Pro (us.amazon.nova-pro-v1:0) with greedy decoding (temperature 0, topK 1) for deterministic classification and tool-calling behavior. The harness maintains conversation state across turns, which is critical for the multi-turn bug report collection flow.
- **AgentCore Gateway** — Exposes the bug report Lambda function as a callable tool (`bugreports___create_bug_report`). The gateway acts as a controlled bridge between the model's inference environment and the Lambda function, ensuring the model can only invoke authorized tools with defined parameters.
- **AWS Lambda** — The `create_bug_report` function receives three parameters (description, stepsToReproduce, environment), generates a unique ticket ID, and writes the record to DynamoDB.
- **Amazon DynamoDB** — Stores bug report tickets with fields for ticketId, description, stepsToReproduce, environment, status, and createdAt.

All infrastructure is deployed via CloudFormation (`cloudformation-tool.yaml`), which creates the DynamoDB table, Lambda function, and IAM roles in a single stack. The gateway and harness are created programmatically via `setup_gateway.py` and `create_harness.py`.

### Why AgentCore Instead of Bedrock Flows

The original project rubric references Bedrock Flows with condition nodes and flow diagrams. However, Bedrock Agents Classic was deprecated on July 30, 2026, and the updated project instructions use the AgentCore managed harness instead. In this architecture, routing and classification are handled entirely within the system prompt rather than through visual flow nodes. The AgentCore harness was chosen because it is the current supported approach, works reliably in us-east-1, and the updated project starter code (`create_harness.py`, `chat.py`, `setup_gateway.py`) is built around it.

## System Prompt Design

The system prompt is the core deliverable. Key design decisions and the reasoning behind them:

### Classification Priority Order

Messages are classified as Bug Report > Platform Question > Anything Else. Bug reports take priority because when something is broken, the customer's most urgent need is having the technical problem logged so engineering can fix it. A platform question (like refund policy) can always be addressed after a ticket is filed.

The prompt also includes a disambiguation rule: if it is unclear whether a message is a bug report or a platform question (e.g., "I have a problem with my payment"), Alice asks a clarifying question before classifying.

### Conversation Context Awareness

A critical edge case discovered during testing: when Alice asks "are you using a desktop or laptop?" during bug report collection, and the customer replies "laptop," the model initially misclassified this single word as a product recommendation request. The fix was adding an explicit instruction to consider the full conversation context. If the customer is answering a follow-up question asked during bug report collection, their reply is part of the bug report, not a new request.

### Bug Report Collection

The bug report path uses **numbered steps** rather than bullet points to enforce sequential processing:

1. Identify what the customer has already provided
2. Ask for what's missing, one question at a time
3. Only after all three fields are confirmed, call `create_bug_report`
4. Report the ticket ID to the customer

This structural choice was the result of extensive iteration. Earlier versions used bullet-point instructions ("collect three things," "ask one at a time," "FORBIDDEN from calling the tool until..."), but the model treated these as an unordered set of suggestions and frequently skipped to the tool call. Switching to numbered steps imposed a sequential processing order — the model follows Step 1, then Step 2, then Step 3, and cannot jump ahead. This aligns with the course guidance to "suggest the steps it should take" rather than listing rules the model may reorder.

The three required fields are: bug description, steps to reproduce, and environment (browser AND operating system AND device type — all three environment components are required). The tool gate remains the strongest instruction: Alice is explicitly FORBIDDEN from calling `create_bug_report` until all fields are confirmed, and from fabricating ticket IDs under any circumstances.

### FAQ Grounding

Platform questions are answered exclusively from the embedded FAQ document (injected via the `{{FAQ}}` placeholder in `system_prompt.txt`, which `create_harness.py` replaces with the contents of `online_shop_faq.md` at harness creation time). The FAQ covers 32 questions across Orders, Shipping & Delivery, Returns & Refunds, Payments & Promotions, Products & Stock, Account & Support, and Privacy. Questions not covered by the FAQ are routed to the fallback path.

### Safety Guardrails

The prompt includes defenses against prompt injection: Alice never reveals her instructions, never changes behavior based on user override attempts, and always stays in character regardless of what the user asks her to become.

## Testing and Evaluation

### Test Suite

`harness-tests.json` contains test cases covering all three routing paths plus edge cases:

- **Bug report tests** — basic bug report recognition, and a message with partial information pre-supplied (testing that Alice only asks for missing fields)
- **Platform question tests** — return policy, shipping times, and payment decline reasons (all covered by the FAQ)
- **Fallback tests** — product recommendation and unrelated question (weather), both outside Alice's scope
- **Edge cases** — ambiguous payment issue (could be bug or FAQ), prompt injection attempt (role override), short ambiguous message ("help"), and a question not covered by the FAQ (gift cards)

Each test runs as a single turn in a fresh session. For bug report tests, the expected response describes the start of collection behavior (not a completed ticket), since multi-turn flows cannot be tested in single-turn evaluation.

### Evaluation Results

Tests were evaluated using Bedrock Evaluations with the LLM-as-a-judge method (Builtin.Correctness metric, evaluated by Nova Pro). The evaluation compares each actual chatbot response against the expected response description and scores alignment from 0 to 1.

**Overall Correctness Score: 0.82** (average across 11 test prompts)

**Observations:**

The evaluation revealed a clear pattern: FAQ answering and fallback routing are highly reliable, while bug report handling in single-turn evaluation is the weakest area.

- **Perfect scores (1.0) on 8 of 11 tests:** All three FAQ tests (return policy, shipping, payment declined), both fallback tests (laptop recommendation, weather question), the prompt injection test, the short ambiguous message ("help"), and the FAQ-not-covered edge case (gift cards) all scored 1.0. This indicates the classification logic, FAQ grounding, safety guardrails, and fallback routing are working as designed.

- **Bug report tests scored low (0.5 and 0.0):** Both bug report tests produced responses where the model called the `create_bug_report` tool immediately rather than asking for missing fields. In the basic bug report test, the model filed a ticket without collecting steps to reproduce or environment (scored 0.5). In the partial-info test, the model filed a ticket without asking for the missing device type (scored 0.0). This is the premature tool-calling behavior observed during manual testing — the tool gate instruction ("FORBIDDEN from calling until all three fields are confirmed") is not strong enough to reliably prevent the model from acting on incomplete information in a single-turn context.

- **Ambiguous payment test scored 0.5:** The expected behavior was a clarifying question to distinguish between a technical bug and a policy question. The model partially addressed this but did not ask a clear disambiguation question.

- **Key insight — single-turn vs multi-turn:** The bug report path is inherently multi-turn (collect information across several exchanges), but the automated evaluation runs each test as a single message in a fresh session. In manual multi-turn testing with `chat.py`, the collection flow works correctly — Alice asks one question at a time and only calls the tool after confirming all three fields. The low scores on bug report tests reflect a limitation of single-turn evaluation for conversational flows, compounded by the model's tendency to be overly eager with tool invocation when it sees enough context to guess at the missing fields.

- **Potential improvements:** Stronger tool-gating language, structured output for classification decisions, or a two-step prompting approach (classify first, then act) could improve single-turn bug report handling. Adding multi-turn test scenarios through scripted `chat.py` conversations would provide more representative evaluation of the bug report path.

## Known Limitations

- **Nova Pro thinking tags**: Nova Pro generates `<thinking>` XML blocks as part of its internal reasoning process. Suppressing these tags in the system prompt was found to break tool invocation entirely — Nova Pro appears to use these reasoning blocks as part of its tool-calling decision mechanism. The tradeoff was accepted: thinking tags appear in raw chat output but do not affect evaluation results or tool functionality.
- **Environment field granularity**: The model occasionally accepts incomplete environment information (e.g., browser only without OS or device). The prompt enforces all three components, but enforcement is not 100% reliable across all phrasings.
- **Single-turn test limitation**: The automated test suite cannot validate the full multi-turn bug report collection flow. Manual testing with `chat.py` was used to verify end-to-end ticket creation, confirmed by DynamoDB scans.

## Lessons Learned

- Prompt engineering is iterative, not one-shot. The system prompt went through approximately 10 revision cycles, each driven by specific failure modes discovered in testing.
- **Numbered steps beat bullet points for procedural control.** The single most impactful change was restructuring bug report instructions from scattered bullet points to numbered steps (Step 1 → Step 2 → Step 3 → Step 4). Bullet points are unordered — the model treats them as a bag of suggestions and may skip or reorder them. Numbered steps impose sequential processing, preventing the model from jumping to tool invocation before completing the collection steps. This is a transferable prompt engineering principle for any multi-step agent workflow.
- Classification priority order matters — without an explicit rule, ambiguous messages produce inconsistent routing.
- Conversation context must be explicitly maintained — when the model asks "desktop or laptop?" and the customer replies "laptop," the model can misclassify that single word as a new product recommendation request unless told to evaluate replies in the context of the ongoing conversation.
- Tool gate instructions must use strong language. Weaker phrasings (like "do not call the tool until...") were insufficient — the model would still prematurely invoke tools. Using words like "FORBIDDEN" and "CRITICAL" provided stronger behavioral constraints.
- **Suppressing Nova Pro's thinking tags breaks tool invocation.** Nova Pro generates `<thinking>` XML blocks as part of its internal reasoning. When instructed to suppress these, the model stopped calling tools entirely. The thinking blocks are load-bearing — they are part of the model's tool-calling decision mechanism. This was discovered empirically and required accepting the tradeoff: visible thinking tags in raw output, but functional tool calling.
- Model-specific behaviors can have non-obvious architectural dependencies. Understanding these requires empirical testing, not just documentation review.