**Goal:** Get the most useful work out of AI models while keeping input effort, cost, and latency low, and accuracy high.

**The working rule:** Minimise cost and latency, subject to accuracy >= X on my real tasks. Accuracy is the constraint. Cost and latency are what you optimise once accuracy is secured.

## How to use this file

- Work through the stages in order. Each stage depends on the previous one.
- Every stage has the same layout: **Why it matters**, **Concepts to understand**, **Read / watch**, **Practice**, **You're done when**.
- Tags: **[All]** applies to everyone using AI. **[Build]** applies when you build software on AI (APIs, agents, pipelines). If you only use chat and coding assistants for a while, skim the [Build] items and come back later.
- Do the practice tasks. Reading without practice is the main reason people stall at this topic.
- Links point to well-known sources, but sites reorganise. If one is dead, search the title.

## Keep four terms separate (from Lesson 1)

| Term | Meaning |
|---|---|
| Tokens | Unit of measurement for text in and out |
| Context window | Capacity of a single request (input + output) |
| Usage limits | Policy and billing rules (messages, tokens per minute, quotas) |
| Compute | Physical work: GPU math, memory, energy, time |

If any later reading confuses these, stop and re-sort the terms.

---

## Stage 1: LLM fundamentals, plus the cost and latency model

**Why it matters:** Every later decision (what to put in context, which model to pick, why an answer was wrong) rests on knowing what the model actually does. Cost and latency are half your goal, so the pricing and speed model belongs here, not at the end.

**Concepts to understand**
- [All] Tokens and tokenisation; why token counts differ between models
- [All] Embeddings: IDs become vectors; meaning becomes contextual in later layers
- [All] Context window: the model's working memory for one request. The system prompt, every message, tool results, tool definitions, and the model's own output (including thinking) all count toward it. Chat apps may drop old turns first-in, first-out. Cached prefixes still count; caching changes the price, not the size. Window size and max output differ by model, so look them up for yours
- [All] Next-token prediction and sampling: why the same question can give different answers
- [All] Attention at a conceptual level only: every token looks at earlier tokens, so memory and compute grow quickly with context length; accuracy and recall can degrade as context grows ("context rot"), and relevant information in the middle of a long input can be used less reliably
- [All] Why hallucinations happen: the model produces plausible continuations, and training and evaluation often reward guessing over saying "I don't know"
- [All] The model is stateless: by default the API remembers nothing, so your app resends the full conversation history with every request. Anything the model "remembers" is text that was sent again. (A beta feature, message threads, can store the conversation server-side so you send only new messages, but threads are short-lived, so your app still keeps the whole conversation)
- [Build] **Cost model:** input vs output tokens are priced differently (output usually costs more); cached input is cheaper; reasoning tokens are billed as output
- [Build] **Latency model:** generation has two phases. *Prefill* reads the whole prompt in parallel and is compute-bound; its delay is the time to first token, which grows with prompt length (with an extra attention term that makes very long prompts grow faster than linearly). *Decode* produces output one token at a time, is memory-bound, and its total time grows roughly linearly with output length. Reasoning/thinking tokens are generated in decode, so a model that thinks first delays the first visible word. Real delays also include queueing under load and network time

**Read / watch** (checked 12 Dec 2026; docs pages change, so re-check dates. Provider docs below are Anthropic's; use the equivalent pages if you use another provider)

Suggested order:

1. **Big picture.** Pick one:
   - Andrej Karpathy, "Intro to Large Language Models" (YouTube, about 1 hour, from 2023). Covers what an LLM is, training, and next-word prediction. Its security section (from about 45:43) is worth revisiting in Stage 6. It does not go deep on embeddings or attention. I did not find a stable link, so search the title.
   - Or Andrej Karpathy, "Deep Dive into LLMs like ChatGPT" (YouTube, 3h 31m, Feb 2025; https://www.youtube.com/watch?v=7xTGNNLPyMI). Watch selected chapters only: tokenization (about 07:47), neural network input/output (about 14:27), internals (about 20:11), inference (about 26:01), and the chapter on hallucinations, tool use and knowledge/working memory. Timestamps come from a third-party chapter list, so they may be off slightly.
2. **Tokens.** Try your own prompts in https://tiktokenizer.vercel.app (it uses OpenAI tokenizers, not Claude's) and in your provider's token-counting tool (Anthropic: https://docs.anthropic.com/en/docs/build-with-claude/token-counting; it is free and returns an estimate, and counts are model-specific). Optional depth: Karpathy, "Let's build the GPT Tokenizer" (YouTube, 2h 13m); it builds a tokenizer from scratch, which is more than Stage 1 needs.
3. **Embeddings, next-token prediction and attention.** 3Blue1Brown, Deep Learning Chapter 5 (https://www.3blue1brown.com/lessons/gpt) and Chapter 6 (https://www.3blue1brown.com/lessons/attention; 26 minutes). Stay conceptual. I did not confirm whether Chapter 5 covers temperature, so cover that in your provider's sampling docs.
4. **Context window.** Anthropic docs, "Context windows": https://platform.claude.com/docs/en/build-with-claude/context-windows. Read "How the context window works", the thinking section, and the overflow section. Then open the models overview table and note the window and max output for the model you use.
5. **Statelessness.** Anthropic docs, "Using the Messages API", section "Multiple conversational turns": https://platform.claude.com/docs/en/build-with-claude/working-with-messages
6. **Long-context limits.** Liu et al., "Lost in the Middle" (https://arxiv.org/abs/2307.03172). Read the abstract, introduction and Figure 1. It tested 2023 models (such as GPT-3.5-Turbo and claude-1.3), so read it for the idea and run your own test on current models later.
7. **Hallucinations.** OpenAI, "Why language models hallucinate" (https://openai.com/index/why-language-models-hallucinate/), then the paper's abstract (https://arxiv.org/abs/2509.04664) if you want more.
8. **Cost.** Anthropic pricing (https://docs.claude.com/en/docs/about-claude/pricing), prompt caching (https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) and thinking (https://platform.claude.com/en/docs/build-with-claude/thinking). Read them with a calculator open. Key facts: output costs more than input; cache reads cost about a tenth of base input; thinking tokens are billed as output.
9. **Latency.** In this order:
   - NVIDIA, "Mastering LLM Techniques: Inference Optimization" (https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/). Read the "Understanding LLM inference" section for prefill, decode and the KV cache. It is technical; stop when it moves to optimisation techniques.
   - Machine Learning Mastery, "The Roadmap to Mastering LLM Inference Optimization" (https://machinelearningmastery.com/the-roadmap-to-mastering-llm-inference-optimization/). A shorter summary of the same two phases.
   - Anthropic docs, "Reducing latency" (https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency). Defines time to first token and lists the levers.
   - Optional, if you like math: the latency model in the appendix of https://arxiv.org/pdf/2609.40098, which models prefill time from input length and decode time as linear in output length.

Dropped from the earlier list: "The Illustrated Transformer". It explains the original translation model, not chat models. If you want an extra visual later, use the author's "Illustrated GPT-2" instead.

**Which source covers which concept**

| Concept | Source |
|---|---|
| Tokens, counts differ by model | Step 2, Deep Dive tokenization chapter |
| Embeddings | Step 3 (Chapter 5) |
| Next-token prediction, sampling | Step 3, Step 1 |
| Attention | Step 3 (Chapter 6) |
| Context window | Step 4 |
| Statelessness | Step 5 |
| Uneven use of long context | Step 6, Step 4 ("context rot") |
| Hallucinations | Step 7, Deep Dive chapter |
| Cost model | Step 8 |
| Latency model | Step 9 |

Gaps that remain: none of these sources states how consumer chat apps store history, beyond the first-in, first-out note in the context-window page. The latency sources are technical and I only saw excerpts of the papers.

**Practice**
1. Take one prompt you use often. Count its tokens with your provider's tokenizer or token-counting tool. Compare to the word count, and try a second tokenizer to see the counts differ.
2. Estimate the cost of 1,000 such requests using the pricing page: input, output, and cached input separately.
3. **Context window:** find the window size and max output for your model. Compute how many tokens your longest typical conversation uses, and what share of the window that is.
4. **Statelessness (needs API access):** make a request that tells the model your name, then send a second request without the first exchange and ask for your name. Then resend the full history and ask again. Note what changes.
5. **Latency (needs API access with streaming):** send the same task with a short prompt and a long prompt, and record time to first token and total time. Then keep the prompt fixed and change the requested answer length. Write down which number moved in each case. Repeat once with thinking or high effort on.
6. Without API access, do the same observation in a chat app: watch how long the first word takes after a long paste, and how long the rest takes after a request for a long answer.

**You're done when** you can explain, without notes: what counts toward the context window and what happens at its limit; why the model must be sent the whole conversation each time; why a long prompt delays the first word and a long answer delays the last word (and why thinking delays the first word too); and why a model can sound confident and be wrong.

---

## Stage 2: Evaluation and measurement

**Why it matters:** You cannot tell whether a shorter prompt, a cheaper model, or a new retrieval setup helped or hurt unless you can measure it. This is the foundation of every optimisation later. Most people skip it and optimise by feel.

**Concepts to understand**
- [All] Define "good" for a task before improving it: what would a correct answer look like?
- [All] A small eval set: 20 to 50 real examples with known good outputs or a clear checklist
- [All] Scoring methods: exact match, checklist, deterministic checks (code runs, tests pass, JSON validates), human review, model-as-judge (and its biases)
- [Build] Track three numbers together per change: accuracy, cost, latency
- [Build] Logging each request: model, tokens in/out, cost, latency, errors (observability)
- [Build] Regression: a change that fixes one case can break another; re-run the whole set
- [All] Vibe checks are fine for exploring, not for deciding

**Read / watch**
- Hamel Husain, "Your AI Product Needs Evals" (hamel.dev). Practical and opinionated.
- Eugene Yan's writing on evals and LLM-as-judge (eugeneyan.com).
- Your provider's docs section on evaluations / "develop your tests" (Anthropic and OpenAI both have one).

**Practice**
1. Pick one recurring task (for example: summarise meeting notes, review a pull request, draft a reply). Collect 20 real inputs.
2. For each, write what a good output must contain (3 to 5 bullet checks).
3. Run your current prompt on all 20 and score them. This is your baseline.
4. Save the set in a file. You will reuse it in every later stage.

**You're done when** you have a baseline score for one real task and can re-run it after changing the prompt or the model.

---

## Stage 3: Context engineering

**Why it matters:** The model only knows what is in its context. Relevant context raises accuracy; irrelevant context raises cost, slows responses, and can confuse the model. Prompt caching also depends on how you lay the context out.

**Concepts to understand**
- [All] Give what is needed and remove what is not
- [All] System instructions vs user instructions: what each is for and how conflicts get resolved
- [All] Avoiding conflicting instructions (old instructions that contradict new ones in a long chat)
- [All] Managing conversation history: when to start a fresh chat, when to summarise
- [All] Context compression and summarisation, and what is lost when you do it
- [Build] Retrieval (RAG): chunking, keyword vs semantic vs hybrid search, reranking
- [Build] Vector databases are a product choice inside retrieval; learn retrieval first, pick a tool later
- [Build] For a small document set, putting the documents in context (with caching) can beat building retrieval
- [Build] **Cache-friendly layout:** stable content (instructions, tool definitions, reference documents) first; changing content last
- [Build] Long-running agents: context grows with every step; plan for compaction, notes, and sub-tasks

**Read / watch**
- Anthropic Engineering, "Effective context engineering for AI agents" (anthropic.com/engineering).
- Anthropic docs, prompt caching and long-context tips (docs.claude.com).
- Provider guides on retrieval / RAG (Anthropic "Contextual Retrieval" post; OpenAI retrieval guide).

**Practice**
1. Take your Stage 2 task. Remove half the context you normally give. Re-run the eval. Note what changed.
2. Reorder the prompt so stable parts come first. If you use an API, check the cached-token count in the response.
3. Write a short summary of a long chat and start a new one from it. Compare answer quality.

**You're done when** you can say, for any prompt, which parts are essential, which are noise, and which are stable enough to cache.

---

## Stage 4: Prompt and task engineering

**Why it matters:** A clear task description gets the right result in fewer attempts. Fewer retries is the cheapest optimisation there is.

**Concepts to understand**
- [All] Clear instructions: goal, audience, constraints, output format, what to do when unsure
- [All] Examples (few-shot): when one good example beats a paragraph of rules
- [All] Task decomposition: split big tasks into steps with checkable outputs
- [All] Structured outputs: JSON or schemas for anything a program will read
- [All] Choosing between a direct answer, reasoning, or tools: use reasoning for multi-step logic and planning, tools for facts and actions, a direct answer for simple lookups and rewriting
- [All] Reasoning effort is a cost/latency/accuracy dial, not always "higher is better"
- [All] Temperature: low for extraction and classification, higher for brainstorming (some newer models restrict this)
- [All] Asking the model to say when it does not know, and to cite where an answer came from

**Read / watch**
- Anthropic docs, Prompt engineering overview: https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
- OpenAI docs, Prompt engineering guide (platform.openai.com).
- Your provider's structured outputs documentation.

**Practice**
1. Rewrite the prompt for your Stage 2 task: explicit goal, constraints, output format, and two examples. Re-run the eval.
2. Try the same task with reasoning off and on. Record accuracy, cost, and latency in a small table.
3. Convert one free-text output into a JSON schema and validate it in code.

**You're done when** you can show, with numbers from your eval set, that a prompt change improved accuracy or cut cost, and you know which change did it.

---

## Stage 5: Tools and orchestration

**Why it matters:** This is where AI stops only writing text and starts doing work: searching, running code, calling APIs, editing files. It is also where cost and latency can explode if you build more than you need.

**Concepts to understand**
- [All] Tool calling (also called function calling): the model requests an action, your code runs it, the result goes back into context
- [All] How coding assistants and chat tools use tools behind the scenes
- [Build] **Start simple:** one good prompt, then a fixed workflow, then an agent only if the steps cannot be known in advance
- [Build] Workflow patterns: prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser
- [Build] Agents: a loop where the model chooses the next action; multiplies token use and latency
- [Build] Model routing: cheap model for easy cases, stronger model for hard ones
- [Build] Sub-agents: a way to keep a big task's context clean by giving each piece its own window
- [Build] API integration basics: auth, rate limits, timeouts, streaming
- [Build] MCP: a standard way to connect tools and data sources; learn it after plain tool calling, when you need to reuse integrations

**Read / watch**
- Anthropic Engineering, "Building effective agents" (anthropic.com/engineering). The most useful single piece on workflows vs agents.
- Your provider's tool use / function calling documentation.
- MCP documentation: modelcontextprotocol.io (read the introduction; go deeper only when needed).
- Documentation of the coding assistant you use most, especially its sections on tools, sub-agents, and permissions.

**Practice**
1. Define one tool (for example, "look up a file" or "fetch a record") and let the model call it. Print every step, including tokens used.
2. Build the same task two ways: a fixed 2-step workflow and an agent loop. Compare accuracy, cost, and latency on your eval set.
3. Try a router: send easy eval cases to a smaller model. Check that the score holds.

**You're done when** you can justify, from measurements, why a task needs a workflow or an agent rather than a single prompt.

---

## Stage 6: Reliability, safety, and failure handling

**Why it matters:** Outputs you cannot trust cost more than they save. Retries and failures also silently inflate cost and latency. And once the model reads untrusted text or can take actions, security becomes part of accuracy.

**Concepts to understand**
- [All] Verify important claims: ask for sources, check them, cross-check with a second method
- [All] Grounding: answers tied to provided documents or tool results
- [All] Prefer deterministic checks over asking the model to check itself: run the tests, validate the schema, recompute the number
- [All] Human approval for risky or irreversible actions (sending, deleting, paying, deploying)
- [All] **Prompt injection:** text in web pages, documents, emails, or tool results can contain instructions the model may follow
- [All] Data leakage: do not paste secrets or sensitive data into tools you have not vetted
- [Build] The risky combination: access to private data + exposure to untrusted content + ability to send data out; avoid having all three at once without controls
- [Build] Least privilege for tools and tokens
- [Build] Failure handling: timeouts, retries with limits, rate-limit backoff, fallback model, malformed output repair
- [Build] Hallucination checks in pipelines: citation verification, second-pass review, confidence thresholds with human fallback

**Read / watch**
- Simon Willison, writing on prompt injection and "the lethal trifecta" (simonwillison.net).
- OWASP, Top 10 for LLM Applications (owasp.org).
- Provider docs on reducing hallucinations and on safety/permissions.

**Practice**
1. Add a deterministic check to your Stage 2 pipeline (schema validation, test run, or a number recomputation). Count how many bad outputs it catches.
2. Write a test document that contains a hidden instruction. See whether your setup follows it. Then add a mitigation.
3. List every action your agent or workflow can take. Mark which ones need human approval.

**You're done when** you can name the ways your setup could fail or be abused and what stops each one.

---

## Stage 7: The optimisation loop

**Why it matters:** Now that you have measurements, you can safely reduce cost and latency without guessing. Optimisation without Stage 2 is just hoping.

**Concepts to understand**
- [Build] The loop: change one thing, re-run the eval, compare accuracy / cost / latency, keep or revert
- [All] Levers, roughly in order of effort:
  1. Shorter, clearer prompts and removing irrelevant context
  2. Prompt caching (stable content first)
  3. Lower reasoning effort where accuracy holds
  4. Smaller model for easy tasks (routing)
  5. Capping output length and requesting concise formats
  6. Streaming (improves perceived latency, not total time)
  7. Batch processing for non-urgent work (usually cheaper)
  8. Parallel calls for independent sub-tasks (lower latency, same or higher cost)
  9. Fewer calls: combine steps that do not need separation
- [Build] Awareness only: fine-tuning or distilling a small model helps when volume is high and the task is narrow; not a starting point
- [Build] Watch your logs for the real cost drivers: long histories, agent loops, retries, oversized retrieved chunks

**Read / watch**
- Provider docs: prompt caching, batch API, rate limits, model selection and latency guides.
- Your own logs from Stage 2. This is the most relevant reading in this stage.

**Practice**
1. Take your best Stage 4 or 5 setup. Apply one lever at a time. Record accuracy, cost, and latency after each.
2. Set your accuracy threshold (for example, at least 90% on the eval set) and find the cheapest configuration that stays above it.
3. Write a one-page summary of what mattered most for your task.

**You're done when** you can state your task's cheapest configuration that meets your accuracy threshold, and show the numbers.

---

## Everyday-use shortcuts (if you are mostly in chat or a coding assistant)

You can get most of the value from Stages 1, 3, 4, and 6 without building anything:

- Start new chats for new topics; paste a short summary instead of carrying a long history.
- State the goal, constraints, and format up front; include one example when the format matters.
- Ask for the answer plus how to verify it; then actually verify the important parts.
- For coding: give the failing test or error, the relevant files, and the expected behaviour; run the tests yourself.
- Use stronger models or reasoning for hard, multi-step problems; use lighter ones for rewriting and simple lookups.
- Require approval before an assistant runs commands or edits files you cannot easily undo.

## Progress checklist

- [ ] Stage 1: explain tokens, context, hallucination, and the cost/latency model
- [ ] Stage 2: baseline eval of one real task
- [ ] Stage 3: context trimmed and ordered for caching
- [ ] Stage 4: prompt improved with measured gains
- [ ] Stage 5: workflow vs agent decision justified by numbers
- [ ] Stage 6: deterministic checks, injection test, approval gates
- [ ] Stage 7: cheapest configuration above your accuracy threshold

## Revisit later

After this loop, deeper topics become approachable: attention in detail, embedding models and search, fine-tuning, multi-agent systems, and building your own evaluation tooling. Pick them based on what your measurements show is limiting you.
