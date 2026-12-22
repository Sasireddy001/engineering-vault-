# CCDV-P Complete Answer Key - 60 Practice Questions

**This file contains all 60 practice questions with full scenarios, multiple-choice options, correct answers, and brief explanations.**

---

## Question 1: Alder Logistics - Parallel Tool Use
**Scenario:** Alder Logistics runs a production support agent that resolves refunds by calling set_order, get_customer, get_shipping_status and get_policy. Traces show four sequential model turns, each with a ~700 ms tool call, and none of the calls depends on another's output. The tools are read-only and the backend handles concurrent requests comfortably. The team already raised the per-turn output budget, but the turn count did not change. Streaming of the final answer is already live, yet customers still wait seconds before any text appears. Every refund needs all four lookups, so the model must stay free to request them together. Engineers want to remove both the repeated model round trips and the stacked tool waits. Select TWO changes that cut end-to-end latency.

**Options:**
A) Force tool choice to a specific tool so the model skips reasoning, and run the four lookups serially to keep results consistent.
B) Keep parallel tool use enabled and add a system prompt instruction telling the model to batch lookups as tool use blocks in one turn.
C) Raise max tokens on each turn so the model has room to plan its steps, which reduces the number of turns the task needs.
D) Run the four lookups concurrently in the application code and return their results together in one user message of tool result blocks.
E) Stream the final assistant answer to the UI while keeping the four serial tool turns, so users perceive faster progress overall.

**Correct Answers:** B, D

**B** - Keep parallel tool use enabled and add system prompt instruction to batch lookups in one turn
**D** - Run lookups concurrently in app code and return results together

**Explanation:** Tools are independent. Model should batch in one turn (B). App can run concurrently (D). Sequential execution wastes time.

---

## Question 2: Birch Clinics - Durable Execution
**Scenario:** Birch Clinics runs an autonomous migration agent that moves 60 scheduling and billing modules from a legacy monolith onto its new patient-records platform. The agent has completed 40 of the 60 modules, and each one followed naming and schema conventions the agent worked out while reading the earlier modules. The run then ended with an error result for reaching its turn limit. The job runner has stored the session ID, and the repository holds the committed changes for the 40 finished modules. Last week's attempt was restarted from a blank session. It cost the full token spend for the first 40 modules again, and the agent used different conventions on the later modules. Finance now wants the repeat cost eliminated, and engineers must be able to trust the finished modules. What is the better recovery?

**Options:**
A) Resume the saved session by its ID with a larger max-turns value, then have the agent re-verify completed modules against the repo
B) Give the remaining 20 modules to parallel subagents in the same session, each with its own max-turns value, then merge their changes
C) Start a new session seeded with a summary of completed modules the agent writes from its own logs, then continue with the remaining 20
D) Raise the default max-turns for the job runner above the largest run seen so far, then rerun the job from module one with that setting

**Correct Answer:** A

**A** - Resume saved session with larger max-turns, then re-verify completed modules

**Explanation:** Resuming preserves work done and conventions used. Re-verification ensures trust in finished modules.

---

---

## Question 3: Granite Health - Approval Gates
**Scenario:** Granite Health runs a claims-processing agent in production inside a sandboxed environment. The agent prompts a human reviewer before every tool call, and most of those calls are file reads and directory listings. Each prompt shows only the tool name, such as "http_request", and reviewers clear hundreds of prompts per shift. Reviewers approve 98% of prompts in under two seconds. In a recent red-team exercise, a step that sent patient records to an unfamiliar external domain was approved, and the reviewer said nothing in the prompt looked unusual. Granite Health's compliance policy requires that a human decision be made before any data leaves the environment, and the security team is already at capacity. Select TWO changes that best restore the value of the approval gate.

**Options:**
A) Allow read-only calls in the sandbox without a prompt, and keep approval prompts for sending data out or deploying changes.
B) Show the exact action in each approval prompt, with the recipient domain and a payload summary, rather than the tool name.
C) Extend the approval timeout and have reviewers read the full conversation transcript before approving each prompt.
D) Replace approval prompts with an anomaly detector that flags unusual tool usage and alerts the security team to investigate.
E) Add a second reviewer to each approval prompt, with both approvals required before the call runs and each decision logged.

**Correct Answers:** A, B

**A** - Allow read-only calls in sandbox without prompt, keep approval for data out/changes
**B** - Show exact action (recipient domain, payload summary) not just tool name

**Explanation:** Read-only in sandbox is low-risk (A). Showing exact action makes approval meaningful (B).

---

---

## Question 4: Indigo Health - PII in Transcripts
**Scenario:** Indigo Health runs a production claims agent that calls an internal CRM tool, and every lookup returns the full customer record. In an audit, Compliance finds Social Security numbers and phone numbers in the model context, in the stored conversation transcripts, and only occasionally in replies shown to customers. Reply leaks are rare. The system prompt already tells Claude to avoid quoting identifiers, yet raw values still appear in transcripts that engineers and analysts read while debugging. The transcript store is already encrypted at rest, and the CRM's response format cannot be changed. Claims handlers need a real phone number only when a callback is actually placed. Select TWO changes that best reduce exposure.

**Options:**
A) Add a system prompt rule forbidding Claude from writing SSNs or phone numbers in replies, and tell it to cite claim IDs instead.
B) Swap SSNs and phone numbers in CRM tool output for placeholder tokens before the model sees them, with the mapping held in app code.
C) Encrypt the transcript store with a customer-managed KMS key and restrict read access to compliance staff, leaving tool results as returned.
D) Store transcripts with tokens in place of PII, restoring real values only at the point of delivery to authorized recipients.
E) Add a regex PII filter on assistant output, covering replies and tool-call arguments, before it is displayed to the customer.

**Correct Answers:** B, D

**B** - Swap SSNs/phone numbers for placeholder tokens before model sees them
**D** - Store transcripts with tokens, restore real values only at delivery

**Explanation:** Tokenize before model (B). Store tokens, restore at delivery (D).

---

---

## Question 5: Gull Travel - Unattended Agent Loop
**Scenario:** Gull Travel runs a nightly job in its booking platform's CI environment: a goal-driven agent is told to raise payments-module test coverage to 85%. No engineer is online while it runs, and the only review is the morning report. Last night's trace shows coverage flat at 71% after hour two, with the agent rewriting the same two test files in turn. The run cost $140. The agent's own end-of-iteration summaries kept describing each rewrite as progress, even though the coverage numbers did not move. The team already has an alert channel that a person checks each morning, and finance wants any single overnight run kept bounded. What best prevents a repeat?

**Options:**
A) Add a system-prompt rule telling the agent to stop and write a report once its own coverage checks stop improving between runs.
B) Add a harness check that halts the run after N iterations with no coverage gain, plus a hard budget and turn cap.
C) Raise the per-run budget and turn cap in the harness, giving the agent room to try other strategies before it is cut off.
D) Move the overnight job to a larger model, giving it stronger planning so it picks different tests to write each pass.

**Correct Answer:** B

**B** - Add harness check halting after N iterations with no coverage gain, plus hard budget/turn cap

**Explanation:** External harness check stops loop, not just prompt instructions.

---

## Question 6: Cedar Mobility - Cache Not Hitting
**Scenario:** Cedar Mobility runs an internal fleet-analytics assistant on Claude. Each morning, an analyst-facing job fans out a batch of 40 analyst questions about the same 90k-token report simultaneously, and every request carries the report behind a cache breakpoint. Analysts watch the answers stream in and complain that the first token takes too long. Usage shows 40 cache writes and no reads, even though the report text is byte-identical across requests. The team already confirmed that the report sits well above the minimum cacheable size and that the questions come after the breakpoint. Results must keep streaming to analysts as they arrive rather than being returned as a finished job. What should the team do first to get hits and lower time-to-first-token?

**Options:**
A) Set the breakpoint's TTL to one hour, so entries written by the concurrent requests stay available to the rest of the batch.
B) Send one request ahead of the batch and release the other 39 once its response starts streaming, so they read the stored prefix.
C) Add a breakpoint after each analyst question, so each request stores its own entry covering the report and that question.
D) Submit the 40 questions through the Message Batches API, so the requests are processed as one job and read the stored report prefix.

**Correct Answer:** B

**B** - Send one request ahead to warm cache, then release others once streaming starts

**Explanation:** Warm cache first, then concurrent requests can read.

---

## Question 7: Basalt Grocers - Model Change Detection
**Scenario:** Basalt Grocers runs a nightly regression suite for its production substitution-recommendation assistant, which calls Claude through a model alias set in configuration. Yesterday's run passed and today's fails on several cases, even though the code, prompt and tool schema are identical and the alias in config is unchanged. Sampling settings were the same both nights. The team keeps full request logs and response traces from both runs, including response metadata. The vendor status page lists only outages and degradations, and it shows none for either day. The on-call lead wants direct evidence about whether the model behind the alias changed, not a theory. Which TWO checks best isolate a vendor-side model change as the cause?

**Options:**
A) Set temperature to 0 and rerun today's suite against the alias, then treat a passing result as showing sampling variance caused the failure.
B) Diff the prompt file, tool schema and application code against yesterday's commit, then read the diff for a change that landed in the repository overnight.
C) Check the vendor's status page and incident history for yesterday and today, then treat a clean record as showing the model was not changed between runs.
D) Replay yesterday's logged requests against a pinned dated snapshot and today's alias, then compare pass rates on the same inputs across the two runs.
E) Read the resolved model identifier from response metadata in yesterday's and today's traces, then compare them for a changed underlying version.

**Correct Answers:** D, E

**D** - Replay yesterday's requests against pinned snapshot and today's alias, compare pass rates
**E** - Read resolved model identifier from response metadata, compare versions

**Explanation:** Replay same inputs (D). Check model ID in metadata (E).

---

## Question 8: Willow Clinics - Uncovered Topics
**Scenario:** Willow Clinics runs a patient-facing health-information bot in production that answers medication questions from a knowledge base of pharmacist-reviewed drug monographs. A patient asks about a drug interaction that the pharmacy team has confirmed is not covered by any document in the knowledge base. The retriever still returns its top-5 chunks, with a best similarity of 0.41 versus 0.80+ for covered topics, and the model writes a confident answer from tangentially related chunks. Compliance requires that uncovered drug questions get a plain not-covered response instead of generated clinical guidance, and the team cannot schedule any embedding retraining before the next audit. Usage logs show patients act on the first lines of a reply and rarely read what follows. Select TWO controls that best prevent this.

**Options:**
A) Fine-tune the embedding model on drug-domain query-passage pairs, so covered topics score further above uncovered ones.
B) Add a system-prompt rule: when the passages lack the answer, the model replies that they do not cover it, using fixed refusal wording.
C) Raise top-k from 5 to 20 and rerank the results, so the interaction passage is more likely to be among the chunks supplied.
D) Set a minimum similarity score on retrieval, tuned on labeled queries, and route queries below it to a canned not-found reply.
E) Add a closing notice to each reply telling users the bot can be wrong and to check drug advice with a pharmacist before acting.

**Correct Answers:** B, D

**B** - System prompt rule: when passages lack answer, reply not-covered with fixed wording
**D** - Set minimum similarity score, route below threshold to canned not-found

**Explanation:** System prompt for lack of answer (B). Similarity threshold (D).

---

## Question 9: Tamarack Freight - LLM Judge Calibration
**Scenario:** Tamarack Freight runs an LLM assistant that drafts customs paperwork and rate quotes. Each deployment is gated by an LLM judge that scores builds from 1 to 5 against one rubric, and any build scoring under 4 fails. Reviewers sampled 300 builds that had passed and found 14% contained critical errors, mostly invoices that break the required schema and totals that do not match line items. In those cases the judge had scored the build confidently, including some 5s, and false fails are rare. The team has no human-labelled data tied to the gate yet, and each build is judged on its own before shipping. They want to cut the rate of bad builds reaching production, with errors missed by the judge as the main concern. Which changes should they make?

**Options:**
A) Tighten the pass cutoff to a score of 5 on the existing rubric, with the judge's top rating required to clear the deployment gate.
B) Re-run the same judge on its passed builds using a stricter prompt, with a build flipped to fail when the new score is under 4.
C) Add code graders for schema and numeric mismatches, with the judge kept for the subjective criteria that code cannot check.
D) Gate on the average judge score across each day's builds, with a mean of 4 or higher required to ship that day's release.
E) Choose the pass cutoff from a precision-recall curve on human-labelled samples, with a tolerable false-pass rate as the target.

**Correct Answers:** C, E

**C** - Add code graders for schema/numeric mismatches, keep judge for subjective criteria
**E** - Choose pass cutoff from precision-recall curve on human-labeled samples

**Explanation:** Code graders for deterministic checks (C). Precision-recall for cutoff (E).

---

## Question 10: Russet Insurance - Tool Selection Errors
**Scenario:** Russet Insurance runs a production claims-support agent that exposes 40 tools in one flat list: policy lookup, claims intake, payments, and fraud screening account for roughly ten each. Over the past quarter its tool-selection error rate has risen to 12% as tools were added. The agent often picks a neighbouring tool with a similar name, such as a payment-status check instead of a claim-status check. Trace analysis shows the tools cluster into four distinct domains, and most tasks touch only one of them. The team has already confirmed that each tool description states its purpose and inputs. Wrong calls that reach payment tools have caused duplicate refunds, and finance requires per-call cost not to rise. Which change best addresses this?

**Options:**
A) Enable parallel tool calls so the agent can try several candidate tools at once, and keep the output that looks right.
B) Move the agent to a larger model and keep the 40 tools in one shared list, relying on stronger reasoning to pick well.
C) Rewrite the 40 tool descriptions with sharper boundaries, and add worked examples for each to the system prompt.
D) Split the 40 tools among four specialist agents by area, and add a router that sends each task to the matching agent.

**Correct Answer:** D

**D** - Split tools among four specialist agents by area, add router

**Explanation:** Router + specialist agents narrows tool choices.

---

## Question 11: Hollow Clinics - Prompt Injection Incident
**Scenario:** Hollow Clinics runs a patient-scheduling assistant in production that can browse the web and send email on behalf of staff. Security confirmed that the agent fetched a vendor web page containing hidden instructions and then emailed internal documents to an external address. The incident is confirmed and ongoing: the agent is still serving staff, and new sessions keep fetching the same page. Observability traces and tool results are purged automatically after a short retention window, and they are the only record of what was sent and to whom; legal must determine what left and who was affected. The agent's runs could reach a shared document-store token and a mail-service key. Security notes that prompt instructions were already shown to be an unreliable barrier. Which THREE actions belong in the immediate response?

**Options:**
A) Harden the system prompt to treat fetched web content as untrusted data, then redeploy the agent with email still enabled.
B) Rotate or revoke the credentials and tokens the agent could reach during the affected runs, treating them as exposed.
C) Disable the agent's outbound email tool, or put it behind human approval, until the investigation is complete.
D) Purge the traces and tool results for the affected sessions from observability storage before more staff can view them.
E) Snapshot request ids, full traces and tool results for the affected sessions before the retention window expires.
F) Switch the agent to a larger model with stronger injection resistance and keep email running at full autonomy.

**Correct Answers:** B, C, E

**B** - Rotate/revoke credentials agent could reach during affected runs
**C** - Disable outbound email tool or put behind human approval
**E** - Snapshot request IDs, traces, tool results before retention expires

**Explanation:** Rotate credentials (B). Disable email (C). Snapshot before retention (E).

---

## Question 12: Alder Travel - Cache Alert
**Scenario:** Alder Travel runs a Claude-powered itinerary assistant in production. Several prompt templates share a long, stable prefix of fare rules and policy text. After a Tuesday deploy, input cost per request tripled and p50 latency climbed. Cache read tokens dropped from about 85% of input tokens to nearly zero, and the only prompt change was a new header line added at the top of one template. While this was happening, every request still succeeded and error rates matched the prior week. Median time to first token rose but stayed inside the agreed objective. Tuesday's cumulative spend stayed under the daily budget threshold, so the overage surfaced only in Wednesday's finance report. The on-call team wants to be paged sooner next time. Which alert would have caught this earliest?

**Options:**
A) Cache-read share of input tokens below a floor for a sustained window, split per prompt template, with deploy markers.
B) Error rate on the Messages endpoint above one percent for five minutes, split per prompt template, with deploy markers.
C) Daily token spend above a fixed dollar line of monthly budget divided by thirty, split per prompt template, with deploy markers.
D) Median time to first token above its SLO for five consecutive minutes, split per prompt template, with deploy markers.

**Correct Answer:** A

**A** - Alert on cache-read share below floor, split per template, with deploy markers

**Explanation:** Cache-read metric would catch this immediately.

---

## Question 13: Nettle Retail - Model Migration
**Scenario:** Nettle Retail runs a production support agent that looks up orders, issues refunds and escalates disputes through several tool calls per conversation. The vendor has announced that the current Claude model will be retired in a few months, and the team plans to move the agent to a newer model before then. The agent's tool schemas and system prompt have been stable for a year and must stay as they are for this migration. Offline spot checks on a few dozen hand-written test prompts look fine. Nettle's customer-facing commitments rule out exposing any customer to an unvalidated model, and the team has a large archive of recorded production conversations with full tool-call traces. Before routing any live traffic, what is the best first step?

**Options:**
A) Rewrite the system prompt to the new model's published guidance, then rerun the spot checks on the model and compare task success to baseline.
B) Route a small share of live production traffic to the new model behind a feature flag, then compare error rates, latency and user feedback against baseline.
C) Run public benchmark suites for coding and tool use on the new model, then compare its scores to the old model's results on the same suites.
D) Replay recorded production conversations, tool calls included, on the new model, then compare task success, tool arguments and stop reasons to baseline.

**Correct Answer:** D

**D** - Replay recorded conversations with tool calls on new model, compare to baseline

**Explanation:** Replay production traces to validate migration.

---

## Question 14: Fennel Games - Git Worktrees
**Scenario:** Fennel Games runs the build pipeline for its live-service multiplayer title, and a team there runs eight coding agents, each in its own git worktree of one repository. An engineer is planning how to assign branches to the agents and ran a short trial first. Disk usage after creating all eight worktrees grew by little more than the size of the checked-out files, even though the repository history is several gigabytes. A commit made by the agent in worktree 3 on a new branch showed up in the branch list of worktree 5 straight away, with no push. Files staged in worktree 3 did not appear in worktree 5's status. Asking worktree 6 to check out the same branch was refused, although the two agents edit different files. Which statement about this setup is accurate?

**Options:**
A) Each worktree has its own working directory, index and local branches and shares one object database, so a branch made in one is invisible to the others until pushed.
B) Each worktree has its own working directory, index and object database, and one branch can be checked out in several worktrees if the agents edit different files.
C) Each worktree has its own working directory but shares one index with the others, so agents need disjoint staged paths, and each branch is tied to one worktree.
D) Each worktree has its own working directory and index and shares one object database, and a given branch can be checked out in only one worktree at a time.

**Correct Answer:** D

**D** - Each worktree has own working directory and index, shares object database, branch in only one worktree at a time

**Explanation:** Git worktrees share object DB but each has own working dir/index. Branch only in one worktree.

---

## Question 15: Willow Mobility - Multi-Agent Cost Justification
**Scenario:** Willow Mobility runs a multi-agent system in production: an orchestrator hands customer-support tickets for its scooter-rental app to five specialist subagents. A cost audit found that token spend per resolved ticket rose sharply after the move from a single agent. Leadership will keep the architecture only if the evidence shows the coordination overhead buys something. The team has a labelled set of past tickets with graded reference answers, and it can replay those through either design. Logs show that some tickets need lookups in several unrelated systems, while others depend on one running conversation history. Which TWO measurements should the team collect before deciding whether to keep the system?

**Options:**
A) Average system-prompt length for each subagent, tracked as an indicator of how specialised each role is.
B) Count of subagent definitions in the codebase, tracked release over release as a sign of architectural maturity.
C) Share of production tasks that split into independent subtasks able to run in parallel without sharing context.
D) Token cost per completed task compared with a single-agent run on the same eval set at matching quality.
E) Developer satisfaction scores for the orchestration code, gathered through an anonymous survey each quarter.

**Correct Answers:** C, D

**C** - Share of tasks that split into independent parallel subtasks without sharing context
**D** - Token cost per completed task vs single-agent at matching quality

**Explanation:** Measure parallelizable tasks (C). Compare cost at same quality (D).

---

## Question 16: Driftwood Freight - Parallel Agent Conflicts
**Scenario:** Driftwood Freight runs a production rate-quoting platform, and its coding coordinator dispatches two parallel coding subagents against one shared working tree. One subagent is refactoring a pricing module while the other adds tax logic, and both edited pricing/core.py. The second write overwrote the first, and CI shows missing changes. Neither subagent raised an error, and the transcripts show no sign that either knew the other was editing the file. Both had read the file at the start of their tasks, and each final report described only its own changes. Both agents also finished well within their turn allowances. The team wants to keep as much work concurrent as possible, since the release window is tight, and needs the merged result to be deterministic. What is the best redesign?

**Options:**
A) Keep both subagents parallel but ask each to re-read the file immediately before every edit and to announce its intended changes in its final report to the coordinator.
B) Give the later-finishing subagent a larger turn budget so it has the room to detect that its edit conflicts with the earlier subagent's changes.
C) Have the orchestrator assign non-overlapping file ownership or isolated worktrees per subagent, and serialize any tasks that must touch the same file.
D) Run the two as one subagent with a merged prompt, so a single context window holds both the refactor and the tax logic to avoid conflicting edits.

**Correct Answer:** C

**C** - Assign non-overlapping file ownership or isolated worktrees per subagent, serialize same-file tasks

**Explanation:** File ownership or isolated worktrees prevents conflicts.

---

## Question 17: Juniper Mobility - Secret in Prompt
**Scenario:** Juniper Mobility runs its fleet-scheduling platform in production through an orchestrator that delegates work to subagents. A deployment subagent needs write access to one staging database. The current design pastes the orchestrator's admin connection string into that subagent's delegation prompt. A security review found that full prompts are kept in transcripts sent to a shared log store, and that the admin credential can alter production schemas even though the subagent only ever writes to staging. In a test, a prompt rule telling the subagent never to repeat the string was ignored when a crafted input asked for it. Company policy says secrets must stay out of model context and that an agent's privileges must match its task, not be restricted afterward by review. Which changes best address the findings?

**Options:**
A) Keep the admin string in the task prompt, with an added rule limiting the subagent to staging writes and forbidding repeats of the value.
B) Give that subagent a dedicated database tool limited to staging writes, with the credential stored in the tool layer's configuration.
C) Pass the admin string to the subagent encrypted, with the decryption key in the same task prompt and have it decrypt only for staging writes.
D) Issue the subagent a short-lived credential limited to staging writes, and stop using the admin string for that delegation step.
E) Let the subagent inherit the orchestrator's admin connection from the runtime, and add a code-review step on its queries before they execute.

**Correct Answers:** B, D

**B** - Give subagent dedicated database tool limited to staging, credential in tool layer
**D** - Issue short-lived credential limited to staging, stop using admin string

**Explanation:** Dedicated tool with scoped credential (B). Short-lived credential (D).

---

## Question 18: Driftwood Games - Failure Localization
**Scenario:** Driftwood Games runs a customer-support agent for its live-service multiplayer titles, backed by a patch-note retrieval index and a refund-policy lookup tool. A run told a player they were ineligible for a refund they actually qualified for, and the postmortem owner must choose what to cite from the incident review. The review shows a routine warning the harness emits on most runs, correct ones included; above-typical token use and a slow final response; and a repeat in a fresh session that gave the same wrong reply, though the index and policy tool are deterministic. It also contains the saved tool results and retrieved passages for that run. Which evidence most directly shows that the failure originated in the model's output rather than the harness, tools or retrieval?

**Options:**
A) The run used more tokens than the median run, and the latency of its final response exceeded the configured alert threshold.
B) The tool results and retrieved passages in context were correct and complete, and the final answer still contradicted them.
C) The final answer was wrong, and rerunning the same question in a fresh session produced the same wrong answer.
D) A tool warning was logged during the run, and the same warning appears in runs that finished with correct answers.

**Correct Answer:** B

**B** - Tool results and passages were correct/complete, final answer contradicted them

**Explanation:** This shows model output is the problem, not tools or retrieval.

---

## Question 19: Yarrow Travel - Prompt Regression
**Scenario:** Yarrow Travel runs a customer support agent in production that handles booking changes and refund disputes, deciding when a case must be escalated to a human. Its system prompt was updated at 09:00 as part of a routine release. By 11:00, sampled-trace scores for correct escalation have dropped from 94% to 71%, and complaints from customers are rising. Every sampled trace is stored with its full inputs and outputs, and every earlier prompt version is retained in the config service. The previous prompt version ran for weeks at the old score, and it can be restored by a flag flip that takes effect in seconds. Nobody has yet reviewed the failing traces, so the cause of the drop is unknown. The on-call engineer must act while complaints continue to arrive. What should the on-call engineer do FIRST?

**Options:**
A) Move the agent to a larger model tier through the config service, confirm sampled escalation scores recover, then review the failing traces offline.
B) Flip the config flag back to the earlier prompt version, confirm sampled escalation scores recover, then analyze the failing traces offline.
C) Keep the new prompt live and pull the failing traces for analysis, confirm the root cause, then flip the config flag back to the earlier version.
D) Add firmer escalation rules to the new prompt and redeploy it, confirm sampled escalation scores recover, then review the failing traces offline.

**Correct Answer:** B

**B** - Flip config flag back to earlier prompt, confirm scores recover, then analyze failing traces

**Explanation:** Mitigate first (rollback), then investigate.

---

## Question 20: Fennel Health - Long Session Summarization
**Scenario:** Fennel Health runs a production patient-support chat assistant that helps members with benefits questions, claim follow-ups, and appointment changes. Sessions are dialogue-heavy, with few tool calls, and often run for hours. The product summarizes the conversation once a token threshold is crossed. When a long session hits that trigger, the user waits many seconds while the summary is written inside that same request, and support tickets describe the chat as frozen. The team already moved the threshold earlier, but members still see the same stall, only more often. Members also rely on details stated early, such as consent preferences and agreed callback times, so those must survive in later turns. Product requires that the chat never visibly pause mid-conversation. What is the best change?

**Options:**
A) Lower the token threshold so summarization fires earlier, which makes each summary shorter and the in-request wait correspondingly briefer.
B) Replace summarization with a sliding window that drops the oldest turns, since dropping messages involves no model call and so no waiting.
C) Run on-demand compaction in the background before the limit and swap the summary in when it returns, so the session never pauses.
D) Switch to clearing of tool results only, because clearing is applied before the prompt reaches Claude and so adds no latency of its own.

**Correct Answer:** C

**C** - Run compaction in background before limit, swap summary in when returns

**Explanation:** Background compaction prevents pause.

---

## Question 21: Birch Retail - MCP Server Transport
**Scenario:** Birch Retail is launching a new MCP server that exposes its product-catalog and order-lookup tools to partner marketplaces and several hundred store-operations clients. Every client is a standard, off-the-shelf MCP client running on its own machine, and all of them will connect over the public internet; Birch can only ask partners to configure a server URL. The security team requires that traffic pass through the company's existing load balancers and that requests carry the same HTTP bearer-token authentication used by Birch's other APIs. A teammate notes that several hosted servers they reviewed use a two-endpoint design, but the platform group wants to avoid designs the specification has since replaced, and it has no capacity to write and maintain custom client libraries for partners. Which transport should the team choose when deploying this new MCP server?

**Options:**
A) Stdio transport, with the client launching the server as a local child subprocess and exchanging messages over stdin and stdout pipes.
B) HTTP+SSE transport, with an event-stream endpoint plus a POST endpoint for messages, the pattern many existing hosted servers use.
C) Streamable HTTP transport, with a single endpoint that takes POSTs and can stream replies, behind standard load balancers and auth.
D) Custom TCP transport, with team-defined framing over persistent sockets, avoiding the header overhead of HTTP per tool call.

**Correct Answer:** C

**C** - Streamable HTTP transport, single POST endpoint, behind load balancers and auth

**Explanation:** Streamable HTTP works with standard HTTP infrastructure.

---

## Question 22: Hollow Energy - Rate Limit Binding Constraint
**Scenario:** Hollow Energy runs a meter-anomaly triage service that sends each incoming field-technician note to Claude as its own API call for classification. During the evening shift the service starts receiving 429 responses, and the team has filed a request for a higher usage tier, which procurement says will take several weeks. The Console shows input tokens at 40% of their limit and requests at 95% of theirs. Each call is tiny: about 300 input tokens, including a short instruction paragraph that is identical across calls, and about 50 output tokens. Notes are independent of one another, arrive through a queue, and downstream consumers can wait a minute for results. Output-token usage is nowhere near its ceiling. Which change best addresses the binding constraint?

**Options:**
A) Group about 20 items into each call and return a JSON array of per-item labels, sharing one instruction block across the group.
B) Place a cache breakpoint after the shared instruction block, reading the repeated prefix from cache on later calls.
C) Set max tokens to a low value on each call, shrinking the output-token reservation counted against the limiter.
D) Instruct the model to return terse single-word labels, keeping each response well below the current 50 output tokens.

**Correct Answer:** A

**A** - Group 20 items per call, return JSON array, share instruction block

**Explanation:** Binding constraint is requests, not tokens. Batching reduces request count.

---

## Question 23: Driftwood Clinics - MCP Authentication
**Scenario:** Driftwood Clinics runs a patient-support agent in production that reaches its CRM through an MCP server. The server authenticates to the CRM with one shared service token that has full read scope. During a red-team exercise, injected text in a ticket caused the agent, which was serving user Alice, to fetch Bob's account. The CRM audit log shows the request arriving under the service token alone, with no user identity attached, and the record was returned without any refusal. The agent's system prompt already tells it to stay within the signed-in user's account, yet the injection worked. The client already strips fields tagged confidential from tool results, but the rest of Bob's account data still reached the model. Compliance requires that a user's session can read only what that user is entitled to see. Which change most directly fixes this?

**Options:**
A) Keep the shared token but have the client redact fields tagged confidential in each tool result before the model sees them.
B) Add a rule to the agent's system prompt limiting CRM lookups to the signed-in user's account ID, and tell it to ignore ticket text.
C) Issue a fresh shared service token per agent session and revoke it at session end, so no token outlives the run.
D) Have the MCP server accept a per-user OAuth token delegated from the signed-in user and check that user's rights on each CRM request.

**Correct Answer:** D

**D** - Accept per-user OAuth token, check user's rights on each request

**Explanation:** Per-user OAuth token enforces user-scoped access.

---

## Question 24: Kestrel Mobility - Metrics Cost
**Scenario:** Kestrel Mobility runs a ride-booking assistant built on Claude in production. Its platform team labels every token and cost metric with session id and user id. After launch, the metrics backend bills sharply for series count and queries time out. Series count grows in step with daily sessions, and a trial of a longer scrape interval barely changed the bill. Finance watches a live per-model, per-feature and per-workspace spend dashboard to catch spikes during the day, and cannot wait for month-end reconciliation. Support engineers also need to pull up the exact run behind a customer complaint, including its tokens and latency. Which change keeps cost visibility with the least loss of debuggability?

**Options:**
A) Remove the token and cost metrics entirely, and rebuild spend from logged request ids at month-end against the billing console.
B) Raise the scrape interval to five minutes and keep session and user labels, cutting stored samples per existing series.
C) Keep model, feature and workspace as metric labels, and record session and user ids as trace span and log attributes instead.
D) Hash the user id into 100 buckets and keep the session id as a label, limiting series growth to a fixed multiple.

**Correct Answer:** C

**C** - Keep model/feature/workspace as metric labels, record session/user as span/log attributes

**Explanation:** Move high-cardinality labels to span/log attributes.

---

## Question 25: Kestrel Travel - LLM Judge Calibration
**Scenario:** Kestrel Travel runs an assistant that summarizes hotel and itinerary details for customers, and a release-gating team built an LLM judge that flags hallucinated summaries as yes or no. The team's labelled sample of 2,000 outputs, scored by human reviewers, shows the judge agreeing with the humans on 91% of items. Reviewers found that only 4% of those outputs actually contained a hallucination. The product lead has pointed to the high agreement figure and wants the judge to block releases automatically. Two earlier model updates shipped with customer complaints about invented amenities, and nobody has yet looked at which individual outputs the judge flagged versus which the reviewers flagged. What is the first action?

**Options:**
A) Cross-tabulate the judge's verdicts against the human labels, then compute precision and recall for the positive class.
B) Compare the judge's 91% agreement with the 85% bar common for model-based graders, then approve it as the release gate.
C) Expand the labelled set to ten thousand items, then recompute agreement and report it with a tight confidence interval.
D) Replace the yes/no verdict with a 1-10 severity score, then tune the release threshold against the score distribution.

**Correct Answer:** A

**A** - Cross-tabulate verdicts against human labels, compute precision/recall for positive class

**Explanation:** Need precision/recall, not overall agreement.

---

## Question 26: Umber Robotics - Uncovered Topics
**Scenario:** Umber Robotics runs a grounded-QA assistant that answers field technicians' questions about its warehouse robots using passages retrieved from an internal knowledge base. Its evaluation suite holds several hundred cases, each built from a question whose answer appears in the retrieved context. The assistant scores well on answer match, passes citation spot checks, and the gold document reliably ranks among the top retrieved results. Since launch, reviewers have found transcripts where a technician asked about a robot model or firmware procedure the knowledge base never documented. Retrieval returned only loosely related pages, and the assistant still gave a confident, specific answer that no source supported. No such situation appears in the suite, so the dashboards stayed green. Which eval addition most directly addresses this?

**Options:**
A) Test cases where the retrieved passages lack the answer, scored on whether the assistant declines to answer rather than guessing.
B) Harder test cases with long, noisy retrieved passages that include the answer, scored on whether the answer matches the reference.
C) Retrieval recall@k on the existing test cases, scored on whether the gold document appears among the top-k retrieved results.
D) Citation checks on the current test cases, scored on whether each claim in the answer links to a quoted retrieved passage.

**Correct Answer:** A

**A** - Test cases where passages lack answer, score on whether assistant declines

**Explanation:** Add cases for uncovered topics.

---

## Question 27: Indigo Media - Multi-Agent Fault Localization
**Scenario:** Indigo Media runs a multi-agent contract review system in production for its licensing deals. An orchestrator delegates to a clause-extractor subagent and a risk-scorer subagent, then composes the final answer. A paralegal reports that the final answer for one licensing contract cites the wrong liability clause. Reprocessing that contract several times has produced the same wrong clause each time. The trace logs record every message, tagged with the parent tool-use identifier of the subagent that produced it, but nobody has yet read the content of the delegation prompts or the returned reports. Any change to prompts or models must pass a legal sign-off cycle, and the team has no evidence of which component first mishandled the clause. What is the best first action to localize the fault?

**Options:**
A) Add a liability-verification instruction to the orchestrator prompt and deploy it, then check whether the next run returns the right clause.
B) Swap the risk-scorer for a larger model and re-answer in the final output is corrected.
C) Re-run the full workflow on the same contract ten times and take the majority liability answer, then check whether the wrong result recurs across runs.
D) Group the trace messages by subagent and read the delegation prompt and returned report at each hop, then note where the wrong clause first appears.

**Correct Answer:** D

**D** - Group trace messages by subagent, read delegation prompt and report at each hop

**Explanation:** Read each hop to find where error first appears.

---

## Question 28: Granite Learning - Timeout Handling
**Scenario:** Granite Learning runs a gateway in front of its production study assistant, and every Claude call goes through one 20-second client timeout. Chat replies finish in a few seconds and work fine. Long-document summaries take 35-50 seconds, hit the timeout, and are retried automatically, so each user request costs 3 full generations and still fails. Logs show the model finishing each attempt after the gateway has already abandoned it. All features share one gateway worker pool. An earlier incident, in which an upstream call stalled silently, exhausted that pool and took chat down. The product team will not accept lower summary quality, and engineering wants a stalled call detected long before a request has run for minutes. What is the best fix?

**Options:**
A) Give long summaries their own longer timeout and enable streaming, retrying only on dropped connections or retryable statuses.
B) Route summaries to a smaller model and keep the 20-second timeout, retrying only on timeouts with a cap of 3 attempts.
C) Remove the client timeout on summaries and let browser disconnects cancel stuck requests, retrying only on dropped connections.
D) Keep the 20-second timeout for summaries and raise retries to 6 with exponential backoff, retrying only on timeouts.

**Correct Answer:** A

**A** - Give long summaries longer timeout, enable streaming, retry only on dropped connections

**Explanation:** Longer timeout for long summaries, streaming, smart retries.

---

## Question 29: Vireo Housing - Context Clearing and Rate Limits
**Scenario:** Vireo Housing runs a production coding agent that maintains its rent-estimation service. During long sessions the agent reads many source files and also calls a rate-limited internal pricing API, whose quota is shared with the leasing team's live tools. Context editing clears old tool results once the prompt grows large. Logs show that after clearing runs, the agent re-calls the pricing API for figures it fetched earlier in the same session, and the call is then rejected for exceeding the rate limit. A retry wrapper already makes these repeated calls eventually succeed, but each repeat still consumes shared quota. Engineers are happy for old file reads to be cleared, since those are bulky and cheap to re-read. What is the most direct fix?

**Options:**
A) Wrap the pricing call in exponential backoff with extra retries, so repeated calls succeed once each rate-limit window resets.
B) Set a cache breakpoint after the pricing results, so a repeat request for the cleared content is answered from the prompt cache.
C) Add the pricing tool to the clearing exclusion list, so its calls and results stay in context while other tool results are still cleared.
D) Raise the clearing trigger to a larger input-token threshold, so pricing results stay in context through most of a long session.

**Correct Answer:** B

**B** - Set cache breakpoint after pricing results

**Explanation:** Cache breakpoint preserves pricing results across context clears.

---

## Question 30: Lantern Housing - Audit Trail
**Scenario:** Lantern Housing runs a property-management platform in which an agent handles tenant and landlord requests and calls internal tools to read and export records. A compliance audit finds an agent token exporting tenant data at 3 a.m. The token is shared by every agent worker, so the same token appears on thousands of calls across many concurrent user sessions each night. Each log entry already records the token's name, the tool name and arguments, and a timestamp. Investigators still cannot tell which user session started the export, or which model turn asked for the call, even after sorting entries by time. Security wants every entry to link back to both the originating session and the specific model turn. Select TWO fields to add to every tool-call entry.

**Options:**
A) The request ID returned by the model API in the response that issued the call, written into the entry with the tool call.
B) UTC timestamps with millisecond precision from a synchronized time source, written into the entry with the tool call.
C) A correlation ID minted at request arrival and forwarded on downstream model and tool calls, written into the entry with the tool call.
D) A one-way hash of the agent token's value, computed when the call is made and written into the entry with the tool call.
E) The model's free-text reasoning summary for the turn, taken from the response and written into the entry with the tool call.

**Correct Answers:** A, C

**A** - Request ID from model API response
**C** - Correlation ID minted at request arrival, forwarded on downstream calls

**Explanation:** Request ID links to model turn (A). Correlation ID links to session (C).

---

## Question 31: Cedar Travel - Dynamic Concurrency
**Scenario:** Cedar Travel runs a production fleet that uses Claude to summarize supplier contracts and rewrite itinerary notes for its booking platform. Many teams share one organization's limits, so spare capacity fluctuates through the day. The fleet runs with static concurrency of 64. It sees 429s whenever neighboring teams run big jobs, and the failed itineraries delay customer confirmations. In quiet periods, such as early mornings, dashboards show the fleet using only a fraction of the throughput the organization could give it while the contract backlog grows. Every response, including each 429, carries headers describing the remaining request and token room, plus a retry-after value. Engineers also note that the wording of the 429 message body has changed between API releases, and the neighbors' peak jobs keep getting larger each quarter. Which design is best?

**Options:**
A) Pin concurrency at the lowest level that stayed error-free during neighbors' busiest jobs, then leave it fixed for the fleet.
B) Read the quota figure from the 429 error message at startup, then fix concurrency at that number for the whole run.
C) Adjust concurrency at runtime, cutting it on 429s and retry-after and raising it while rate-limit headers show room left.
D) Raise concurrency from 64 to 128 and keep it there, so more requests are in flight while neighboring teams' jobs are quiet.

**Correct Answer:** C

**C** - Adjust concurrency at runtime, cut on 429s/retry-after, raise when headers show room

**Explanation:** Dynamic concurrency based on rate-limit headers.

---

## Question 32: Tamarack Labs - MCP Policy Enforcement
**Scenario:** Tamarack Labs runs a payments reconciliation platform and, to meet its audit requirements, delivered a set of deny rules and an MCP server allowlist to every engineer laptop through an MDM-deployed managed-settings.json. Security tests confirm the policy blocks the denied tools locally. Engineers now also start Claude Code cloud sessions on the same repositories, and a recent audit sample showed those sessions connecting to an MCP server that is not on the allowlist and running a tool the deny rules prohibit. Engineers have commit rights on every repository, and the security team requires a control that engineers cannot alter and that does not depend on which device or repository a session uses. What closes the gap?

**Options:**
A) Re-push the deny rules and MCP allowlist through MDM with a broader scope, so they follow each engineer's account into cloud sessions; laptops keep the MDM file.
B) Commit the deny rules and MCP allowlist to each repository's claude/settings.json, so cloud sessions read them from the clone; laptops keep the MDM file.
C) Define the deny rules and MCP allowlist as server-managed settings in the admin console, so cloud sessions receive them at sign-in; laptops keep the MDM file.
D) Add the deny rules and MCP allowlist as written instructions in each repository's CLAUDE.md, so cloud sessions follow them; laptops keep the MDM file.

**Correct Answer:** C

**C** - Define as server-managed settings in admin console, cloud sessions receive at sign-in

**Explanation:** Server-managed settings apply to cloud sessions.

---

## Question 33: Dune Learning - Abuse Detection (Repeat)
**Scenario:** Dune Learning runs a language-practice app whose free-tier chat feature calls Claude through a single shared API key, with all traffic passing through the company's own API gateway. The finance lead noticed an unexpected cost jump the next morning. Logs show that from 02:00 to 04:00 this key produced about 40x its normal output tokens, from many different IPs, with long near-identical prompts. The only dashboard in place shows organization-wide daily token totals, which barely moved. The burst ended on its own before anyone was awake, the key was not known to be leaked, and the organization's rate limits were never reached, so no users saw errors. Management wants to catch such an episode while it is happening and limit what any single identity can consume. Select TWO controls most direct for detecting and containing this abuse.

**Options:**
A) Alert on per-key and per-user token rate versus a trailing baseline, paging the on-call on sustained spikes.
B) Add a system prompt rule, instructing Claude to decline repeated or unusually long prompts from callers.
C) Rotate the feature's API key on a nightly schedule, limiting a leaked key's usable lifetime to one day.
D) Move the organization to a higher rate-limit tier, absorbing the overnight burst without 429 errors for users.
E) Enforce per-user token quotas at the gateway, rejecting calls once an identity spends its tier's budget.

**Correct Answers:** A, E

**A** - Alert on per-key/per-user token rate vs trailing baseline
**E** - Enforce per-user token quotas at gateway

**Explanation:** Real-time alerts (A). Per-user quotas (E).

---

## Question 34: Nettle Utilities - Privacy-Preserving Traces
**Scenario:** Nettle Utilities runs a customer-support assistant built on Claude, and every production request emits a trace whose spans carry customer names, emails and document text uploaded by users. A central reliability team wants to analyze these traces across all tenants to find systemic failures by customer, feature and configuration. The privacy officer has ruled that the shared analysis store must not hold raw personal data, whatever dashboards or models sit on top of it. The team also says that stripping the span attributes would leave them unable to tell which cohorts are failing. Occasionally an escalated incident does require reading the original payload. Traces contain customer names, emails and document text. Select TWO controls that best protect data while preserving cohort analysis.

**Options:**
A) Tokenize customer names and emails with stable pseudonyms and redact document text before traces reach the shared analysis store.
B) Keep only timestamps and status codes from each span in the analysis store, dropping the attribute payloads at ingestion.
C) Mask names and emails in the dashboard layer, and encrypt the underlying trace tables at rest in the shared analysis store.
D) Hold raw traces in a separate, access-restricted store with a short retention period, opened only for escalated investigations.
E) Instruct the analysis model via its system prompt not to quote personal data, and screen its reports for names and emails.

**Correct Answers:** A, D

**A** - Tokenize names/emails, redact document text before reaching shared store
**D** - Hold raw traces in separate access-restricted store with short retention

**Explanation:** Tokenize for analysis (A). Separate restricted store for raw data (D).

---

## Question 35: Dune Freight - Unattended Agent Failure Detection
**Scenario:** Dune Freight, a freight forwarder, runs a weekly scheduled agent in its CI pipeline to reconcile customs manifests for production shipments. Three weeks ago the runner's credential expired, and every run since has failed at startup, before the agent process launched or read its prompt. Nothing was reconciled, and nobody noticed for three weeks, because failure messages were sent by the agent's own final step. The weekly cadence is fixed by the customs broker's filing cycle and cannot change. The operations team watches its alert channel around the clock but rarely opens the repository where past run output is kept. Leadership wants failures surfaced even when the agent itself never runs. Select TWO changes that best close this gap.

**Options:**
A) Shorten the schedule from weekly to daily, so a failed run is noticed sooner by whoever reads the agent's output.
B) Add a workflow-level notification step that fires on a non-success job conclusion and posts to the team's alert channel.
C) Add an external dead-man's-switch check that alerts if no completion record appears within the window after each scheduled start.
D) Have the agent commit a run summary to the repository each week, giving engineers a record to audit past runs.
E) Add a prompt instruction telling the agent to post a failure message to the team channel as its first action, before other work.

**Correct Answers:** B, C

**B** - Add workflow-level notification on non-success job conclusion
**C** - Add external dead-man's-switch check if no completion record appears

**Explanation:** Workflow-level notification (B). External health check (C).

---

## Question 36: Pebble Utilities - PII in Logs
**Scenario:** Pebble Utilities runs a production support assistant built on Claude that looks up customer accounts through tool calls. Its tracing middleware wraps every model and tool call and ships spans to the central logging platform. During a routine audit, a tool result containing customer emails was found written to application logs, in the middleware's span attributes. The raw result is recorded as it comes back from the tool, before Claude ever processes it. Compliance wants this prevented in future, not merely limited after the fact. Many engineers and the on-call team already have search access to those logs, and the existing retention window is not what compliance objects to. Which control is most direct?

**Options:**
A) Limit log index search to the on-call team, with a quarterly review of the access list to confirm the team is current.
B) Add a system prompt rule telling Claude to mask email addresses in tool call arguments and in its tool output summaries.
C) Redact tool output and prompt attributes in the telemetry pipeline before export, with payload capture off by default.
D) Purge the application logs with a weekly scheduled job, with retention of stored emails capped at seven days.

**Correct Answer:** C

**C** - Redact tool output and prompt attributes in telemetry pipeline before export

**Explanation:** Redact in pipeline before export.

---

## Question 37: Russet Media - Cache Warmup
**Scenario:** Russet Media runs a customer-support assistant for its streaming service in production, with a long system prompt shared by every request. The team rolls out a revised system prompt to 10% of traffic. Input cost per request in that cohort rises 4x for the first hour, then returns to normal without anyone intervening. No behavior changed. Request logs show the same model snapshot as before, input token counts per request matching the previous prompt, no timeouts, and a flat retry rate. The billing breakdown shows discounted input tokens nearly vanishing at deployment and recovering gradually over the hour. Leadership plans to expand the rollout to 50% tomorrow and wants no repeat of the spike. What is the most likely cause and the best mitigation?

**Options:**
A) Client retries resent the full prompt after timeouts, so raise the client timeout and reduce the retry count for the cohort.
B) The cohort was moved to a pricier model snapshot with the new prompt, so pin it to the earlier snapshot until pricing is reviewed.
C) The edited prompt prefix no longer matches cached entries, so warm the new prefix and widen the rollout in gradual steps.
D) Requests now carry more input tokens from the revised prompt, so shorten the prompt text and lower the token budget for the cohort.

**Correct Answer:** C

**C** - Edited prompt prefix no longer matches cached entries, warm new prefix and widen rollout gradually

**Explanation:** Prompt change broke cache warmup. Warm new prefix and gradual rollout.

---

## Question 38: Granite Insurance - Circuit Breaker
**Scenario:** Granite Insurance runs a claims-assistant chat backend on a shared worker thread pool that also serves its policy-lookup and claims-status endpoints. During a provider-wide incident, its Claude calls return 529 responses. Each request retries 3 times with backoff, and traces show nearly every call still fails after the final attempt, so threads stay occupied for the whole retry window. p99 latency has reached 90 seconds, and the exhausted pool now takes down the unrelated endpoints. The provider's status page gives no recovery estimate. Product owners accept a short, simplified reply in chat during outages. On-call engineers want normal behavior to resume automatically once Claude recovers, without manual intervention or a full traffic surge at the first sign of recovery. What is the best change?

**Options:**
A) Enlarge the thread pool and extend the request timeout, so more requests can wait out the overload without being dropped by the gateway.
B) Wrap Claude calls in a circuit breaker that opens above an error-rate threshold, fails fast to a degraded reply, and probes with trials.
C) Poll a health endpoint every 5 seconds and restart the pods whenever a 529 is seen, so fresh pods clear out any stuck connections.
D) Raise per-request retries to 6 with longer backoff, so each user request eventually succeeds once the provider incident has passed.

**Correct Answer:** B

**B** - Wrap in circuit breaker, open above error-rate threshold, fail fast to degraded reply, probe with trials

**Explanation:** Circuit breaker prevents pool exhaustion and enables automatic recovery.

---

## Question 39: Amber Housing - Refund Protection
**Scenario:** Amber Housing runs a production tenant-support agent that can call a refund tool to issue rent and deposit credits. A red team found that the input prompt-injection classifier blocks 92% of attacks, but encoded and multilingual variants still reach the agent. In testing, several injected messages persuaded the agent to disregard its system prompt, including the section that warned it about attack patterns. The team has already retrained the classifier twice, and each time the red team found fresh encodings within days. Logs also show the refund tool currently processes whatever order ID and amount the agent supplies, and refunds issue immediately with no review. Leadership wants protection that does not depend on the model recognising an attack. Select TWO additions that make the system resilient to the remaining 8%.

**Options:**
A) Retrain the classifier weekly on newly found bypass samples, and keep tuning until it blocks 99.9% of the red-team attack set.
B) Add a system prompt section listing known encoding tricks and non-English attack phrasings, and tell the agent to refuse refunds on a match.
C) Add a second LLM classifier in front of the agent, tuned on encoded and multilingual inputs, and block the refund call when either one flags it.
D) Validate refund arguments server-side against the signed-in user's records, and reject order IDs missing from that user's own order list.
E) Enforce refund amount limits and a per-session cap server-side, and route requests above a set value to a human for approval.

**Correct Answers:** D, E

**D** - Validate refund arguments server-side against user's records
**E** - Enforce refund amount limits and per-session cap, route above threshold to human

**Explanation:** Server-side validation (D). Amount limits and human approval (E).

---

## Question 40: Juniper Telecom - Judge Bias
**Scenario:** Juniper Telecom runs a support-assistant evaluation pipeline in production. One Claude model drafts the answers, and the same model also serves as the judge, scoring each answer against a fixed rubric that already includes worked examples at every score level. Juniper's quarterly report ranks candidate generators from different vendors using these judge scores. On human-labelled sets, the judge rates its own outputs 0.4 points higher than humans do. It shows no such gap on another vendor's outputs, and its overall agreement with humans across the pooled set looks acceptable. Generator names are already absent from the items the judge sees, yet the gap persists, and the judge cannot reliably say which answers it wrote. Which actions best address this problem?

**Options:**
A) Extend the judge prompt with twenty more few-shot examples of human-scored answers spanning the full range of rubric score levels.
B) Remove generator names and model identifiers from the item metadata that is passed to the judge before it scores each answer.
C) Check judge-human agreement separately for each generator on labelled data before relying on cross-model comparisons built on judge scores.
D) Replace the current judge with a model from a different family, or score with a panel of judges drawn from several model families.
E) Add a line to the judge prompt stating that some answers come from the judge model itself and must be graded as a third party would.

**Correct Answers:** C, D

**C** - Check judge-human agreement separately for each generator on labeled data
**D** - Replace with model from different family or panel of judges from several families

**Explanation:** Check agreement per generator (C). Use different model family (D).

---

## Question 41: Fennel Mobility - Biased Sampling
**Scenario:** Fennel Mobility runs a ride-dispatch platform and, to control storage cost, adopted error-biased retention: nearly every failed task trace is kept, while only a small share of successful traces is stored. Engineers rely on the retained failures for debugging and want to keep them. After the change, a dashboard computed over stored traces reports a 31% task-failure rate, while the always-on run counter, which increments on every execution, shows about 0.8%. Switching the dashboard from a 7-day to a 30-day view left the figure essentially unchanged, and the sampling decision for each trace is logged alongside it. Leadership will cite these rates in a quarterly reliability review and needs them to match production reality. Which fix makes trace-derived rates trustworthy?

**Options:**
A) Lower the error keep-rate to 10% and recompute the ratio, or cap retained error traces per service so failures stop dominating the store.
B) Compute the rate only over traces stored since the policy change, or over a fixed recent window so older sampling mixes drop out of the figure.
C) Weight each stored trace by the inverse of its retention probability, or take headline rates from run counts recorded on each execution.
D) Average the stored failure rate over a rolling 7-day window, or lengthen the window to 30 days so more normal traffic dilutes the retained errors.

**Correct Answer:** C

**C** - Weight each stored trace by inverse of retention probability, or use run counts

**Explanation:** Weight by inverse retention probability or use run counts.

---

## Question 42: Zephyr Pharma - Framework Approval
**Scenario:** Zephyr Pharma runs production agents that triage adverse-event reports and draft regulatory correspondence. The platform team must approve one framework for all agent projects. In a pilot, engineers lost several days tracing a wrong classification because the prompts, tool definitions and model responses were assembled internally and could not be viewed, so they had to read the framework's source code. A second team found that one retrieval step fit the framework's abstraction poorly, but they could not simplify it without rewriting the surrounding application. Zephyr uses a single model provider with no plans to add another, its teams already have their own workflow designs, and compliance requires that agent state stay exportable if the framework is ever dropped. Which TWO conditions should be satisfied before approval?

**Options:**
A) The framework supports replacing individual steps with direct API or SDK calls, leaving the rest of the application intact.
B) The framework offers one interface across the major model providers, although only one provider is in use today.
C) The framework includes a maintained library of prebuilt agent templates, covering the most common industry workflows.
D) The framework provides a managed memory store for agent state, keeping the data in a proprietary format teams cannot export.
E) The framework exposes the prompts, tool schemas and responses it sends, letting engineers inspect them without reading its source.

**Correct Answers:** A, E

**A** - Framework supports replacing individual steps with direct API/SDK calls
**E** - Framework exposes prompts, tool schemas, and responses for inspection

**Explanation:** Replaceable steps (A). Visible prompts/responses (E).

---

## Question 43: Nettle Legal - Coverage Gap
**Scenario:** Nettle Legal runs a Claude-powered assistant that helps customers order and amend document-preparation services. The team's 300-case eval suite, written by engineers from their own expectations of customer requests, passed the release. Post-launch analysis shows 22% of real user requests concern order modifications, an intent that makes up under 2% of the suite. Transcripts show customers phrase these requests tersely, often change several details at once, and often write close to a filing deadline, unlike the suite's polished examples. Nettle's privacy team permits use of scrubbed production transcripts, and reviewers can label them. Releases ship monthly, and the mix of intents has shifted since launch. What is the best way to close this coverage gap?

**Options:**
A) Draw labeled cases from scrubbed production traffic, stratified by intent, and size each intent's share by its volume and business risk.
B) Track thumbs-down and escalation rates on live order modification traffic, adding cases to the suite only once those rates rise after launch.
C) Have product specialists write new order modification cases by hand, enough to give that intent as many cases as the suite's largest intent.
D) Replicate the existing order modification cases ten times over, so that intent weighs in the aggregate score as much as it does in production.

**Correct Answer:** A

**A** - Draw labeled cases from scrubbed production traffic, stratified by intent

**Explanation:** Sample from production traffic stratified by intent.

---

## Question 44: Granite Retail - Learning Loop Priority
**Scenario:** Granite Retail runs an LLM-powered product-recommendation service in production. A postmortem on a recent incident shows it ran for 3 hours before anyone noticed. Once the on-call engineer was paged, mitigation took 40 minutes, and responders followed the runbook without errors. The same failure type appeared in last quarter's review. That review's action items were logged as tickets and closed as documented, but nothing was added to the dashboards, alerting, or automated test suites. Customer complaints, not any internal signal, finally surfaced this incident. Provider status pages and API error logs show no outage or degradation. The failure came from the team's own prompt change. With limited engineering time before next quarter's review, which finding should be given the highest priority for the learning loop?

**Options:**
A) Detection coverage: turn last quarter's action items into monitors and evals that would have flagged this failure early.
B) Recovery speed: invest in one-click rollback tooling so mitigation after detection takes a few minutes instead of 40 minutes.
C) Vendor reliability: migrate to a model provider with a stronger reliability record, so this failure type stops recurring.
D) Responder performance: keep the incident process unchanged, so the team's strong on-call response stays the model going forward.

**Correct Answer:** A

**A** - Detection coverage: turn action items into monitors and evals

**Explanation:** Converting action items to monitors prevents recurrence.

---

## Question 45: Heron Logistics - Routing Improvement
**Scenario:** Heron Logistics runs a production support triage system for its freight-tracking platform. A triage orchestrator routes each incident to either a network-diagnostics subagent or an infra-diagnostics subagent, and each specialist has its own scoped toolset that the security team deliberately kept separate. Traces show about 30% of DNS incidents go to the wrong specialist, and both descriptions currently say "diagnoses connectivity and service problems." The on-call team has a few hundred past incidents, each tagged with the specialist that eventually resolved it. They want a fix that works without adding cost or latency to every incident, and they want evidence that any change actually reduces the wrong-specialist share rather than relying on spot checks. Select TWO actions that improve routing most directly.

**Options:**
A) Replay logged incidents with known correct specialists through the orchestrator after each edit, comparing the misrouted share with the baseline.
B) Merge the two specialists into one diagnostics subagent that holds both toolsets, leaving the orchestrator a single delegation target for these incidents.
C) Have the orchestrator dispatch each incident to both subagents in parallel, keeping the first response returned and discarding the other result.
D) Switch the orchestrator to a larger model, letting it infer the boundary between the specialists while both descriptions keep their current wording.
E) Rewrite both subagent descriptions to list the symptoms each specialist owns and the cases it declines, giving each a different set of example triggers.

**Correct Answers:** A, E

**A** - Replay logged incidents with known specialists after each edit, compare misrouted share
**E** - Rewrite descriptions to list symptoms owned and cases declined

**Explanation:** Replay to measure (A). Better descriptions (E).

---

## Question 46: Zephyr Media - Online Evaluation Benefits
**Scenario:** Zephyr Media runs a Claude-powered article recommendation and summarization assistant for its subscribers. Until now the team judged quality only against a curated golden set of several hundred examples assembled before launch, and every release passed it. After launch, support tickets describe problems that the set never exercised, such as mixed-language queries and requests about breaking news. The team also notices that the retrieval index is refreshed daily and that several tool integrations behave differently than the test fixtures did. Leadership is now considering adding evaluation on live production traffic alongside the golden set, and asks which benefits are genuinely specific to measuring quality on live traffic rather than on the offline set. Which TWO are genuine advantages of online evaluation over an offline golden set?

**Options:**
A) It reveals failure modes and input types the team never foresaw, ones missing from the examples chosen when the set was built.
B) It scores unreleased candidate versions with no user exposure, leaving no traffic sampling or rollout controls to manage.
C) It supplies ground-truth labels for incoming requests, taken directly from user feedback signals such as ratings and retries.
D) It measures quality under production conditions, such as changing user queries and the current state of the retrieval index and tools.
E) It replaces the pre-release regression suite, with live metrics flagging a bad change within minutes of its rollout to users.

**Correct Answers:** A, D

**A** - Reveals failure modes and input types never foreseen
**D** - Measures quality under production conditions (changing queries, retrieval state)

**Explanation:** Reveals unforeseen failure modes (A). Measures under production conditions (D).

---

## Question 47: Cedar Robotics - Chunking Strategy
**Scenario:** Cedar Robotics runs a financial-research assistant that answers analyst questions from a 10-K corpus split into 800K chunks and searched with both vector and keyword retrieval. Chunks read like "Revenue grew 3% over the prior quarter" and never name the company, filing or period. Queries naming a specific company and quarter retrieve chunks from the wrong filings, and an audit found the correct filing's chunks often rank well below the top 50. Each filing runs to hundreds of pages, far beyond the embedding model's input window, and the same boilerplate sentences recur across many issuers. Re-indexing is a one-time job, but finance wants the LLM spend for it kept predictable. What is the best fix?

**Options:**
A) Ask the model to compare each retrieved chunk's company with the query and drop mismatches, raising top-k from 10 to 50 to refill the result list.
B) Re-split the corpus into single-sentence chunks before embedding, so each vector is sharpened around one fact and the company and quarter that fact concerns.
C) Prepend a short LLM-generated context (company, filing, period) to each chunk before embedding and BM25 indexing, with prompt caching to cap generation cost.
D) Prepend the full parent filing text to each chunk before embedding, so each vector reflects the whole document the passage was taken from.

**Correct Answer:** C

**C** - Prepend LLM-generated context (company, filing, period) to each chunk, with prompt caching

**Explanation:** Add context to chunks with prompt caching.

---

## Question 48: Dune Payments - TTFT Requirement
**Scenario:** Dune Payments runs a voice assistant for its card-support line in production. Each customer turn first passes through an intent routing step, which only needs to produce a short label, and then a reply is generated on the largest model, which also performs the routing. The product requirement is that the first spoken word reach the caller within 700 ms. Traces show time-to-first-token on the largest model is 1.6 s at p95. The audio path currently holds the reply text until a full sentence has arrived before starting text-to-speech. Replies are rarely truncated, and finance requires that cost per call not rise. Select TWO changes that best fit the budget.

**Options:**
A) Send the intent-label step to a smaller model at low effort, and keep the largest model for the turns that need deeper reasoning.
B) Turn off streaming and return the reply as one response, so the audio path parses a single payload instead of many events.
C) Raise max tokens to the model limit so replies finish in one pass, which avoids a retry and a second round trip.
D) Stream the reply from the model and start text-to-speech on the first text delta, rather than buffering a full sentence first.
E) Generate candidate replies for the likely intents on the largest model while routing runs, then play the one that matches the label.

**Correct Answers:** A, D

**A** - Send intent-label step to smaller model, keep largest for deeper reasoning
**D** - Stream reply, start TTS on first text delta

**Explanation:** Smaller model for routing (A). Stream and start TTS immediately.

---

## Question 49: Russet Retail - Jailbreak Tuning
**Scenario:** Russet Retail runs a banking assistant for its store-card customers, and a jailbreak screen sits in front of the model. Over the past month, support tickets show benign users being blocked when they ask about "bypassing" travel document checks, for example how to skip a queue at a passport desk. During the same period, red-team logs show a new attack style slipping through unflagged. The security team already ruled out tightening anything that would raise the share of legitimate customers turned away, and it wants every change to be shown not to reintroduce earlier failures. The assistant answers general questions and can also call tools that transfer funds and update payee details. Select TWO actions that best tune the screen.

**Options:**
A) Add the new attack's prompt wording to a pre-filter blocklist, with fuzzy keyword matching to catch close rewordings.
B) Lower the screen's global score threshold until the new attack style is flagged, then recheck the false positive rate weekly.
C) Log missed attacks and false positives in a versioned test set, and require precision and recall checks before each change.
D) Replace the screen with a system prompt rule telling the model to refuse requests about bypassing security controls.
E) Apply strict blocking before tool calls that move money, and softer flag-for-review handling on informational chat turns.

**Correct Answers:** C, E

**C** - Log missed attacks and false positives in versioned test set, require precision/recall checks
**E** - Strict blocking before money-moving tools, softer flagging on informational chat

**Explanation:** Versioned test set with precision/recall (C). Risk-based blocking (E).

---

## Question 50: Heron Energy - Capacity Management
**Scenario:** Heron Energy runs a Claude-powered assistant that answers billing and outage questions for utility customers. Capacity is degraded. Interactive chat and a bulk backfill that re-summarizes years of archived service tickets share one client, and the backfill consumes most capacity, so chat p95 latency has quadrupled. Logs show chat requests queued behind backfill calls, with rate-limit errors hitting both workloads. Total throughput is already at the account's ceiling. The backfill has no deadline beyond finishing within a few days, and nobody reads its output interactively. Customers are abandoning chats, and product requires chat to keep its current model quality. Lengthening chat's retry waits during an earlier incident only made users wait longer. Which changes best restore chat latency?

**Options:**
A) Give chat requests queue priority and isolate the backfill in its own pool with a lower concurrency cap.
B) Move chat to a smaller model on the shared client and keep the backfill on its current larger model.
C) Raise the shared concurrency cap and add retry jitter, giving both workloads more slots under load.
D) Send the backfill through the Message Batches API and keep chat on the synchronous Messages endpoint.
E) Lengthen chat retry backoff and add jitter, letting rate-limited requests spread out as the backfill runs.

**Correct Answers:** A, D

**A** - Give chat queue priority, isolate backfill in own pool with lower concurrency
**D** - Send backfill through Message Batches API, keep chat on synchronous Messages

**Explanation:** Priority queue for chat (A). Batches API for backfill (D).

---

## Question 51: Quarry Mobility - Eval Gate Design
**Scenario:** Quarry Mobility runs a ride-matching assistant in production, with a 600-case eval suite spanning six categories: fare disputes, safety incidents, accessibility requests, multilingual queries, driver onboarding, and refunds. A full run takes 45 minutes and costs enough that engineers batch many prompt changes into one pull request. Because the batches are large, a failing eval is hard to trace to a single change. Nearly every pull request edits prompt files. Leadership requires that eval results block a prompt change before it ships, and a review of past incidents found that most regressions appeared in categories whose cases rarely fail. Which gate design best keeps quality protected while shortening feedback?

**Options:**
A) Replace the suite with a fixed 60-case subset of the most stable cases on each pull request, with a blocking pass threshold on that subset.
B) Run the full suite only on pull requests that change files in the prompts directory, with a blocking threshold on the result.
C) Run a stratified smoke tier on each pull request and the full suite on merge to main and nightly, with a blocking threshold on each tier.
D) Run the full suite nightly on main, and have a reviewer check each prompt diff before merge, with a blocking threshold on the nightly run.

**Correct Answer:** C

**C** - Run stratified smoke tier on each PR, full suite on merge/main/nightly

**Explanation:** Stratified smoke tier for fast feedback, full suite for comprehensive check.

---

## Question 52: Lantern Insurance - Eval Extension
**Scenario:** Lantern Insurance runs a claims-processing coding agent that patches internal policy-calculation repositories, each task confined to its own task directory. The team's eval scores only the final repository state with code-based graders. A new agent version passes this task-outcome eval at the same rate as the old one, so the release looked safe. Reviewing production traces, an engineer finds its median run now makes 3x more tool calls, and some runs edit files outside the task directory, including shared configuration used by other teams. Compliance requires that agents never modify files outside their assigned scope, and the team lacks the capacity to hand-review traces. The current outcome test set is stable, and its pass-rate estimates have matched production results. Select TWO changes that best extend the eval design.

**Options:**
A) Track tool-call count and token spend for each run as eval metrics, adding a release-gate budget set relative to the baseline version.
B) Add prompt instructions to limit tool calls and keep edits inside the task directory, then rerun the eval to confirm the pass rate holds.
C) Add deterministic trajectory assertions on permitted tools and writable file paths, marking runs that violate them as failed in the eval.
D) Replace the code-based outcome graders with an LLM judge scoring final results against a rubric giving a more sensitive quality signal.
E) Expand the outcome test set from 50 to 500 cases across task types, making small pass-rate differences between versions detectable.

**Correct Answers:** A, C

**A** - Track tool-call count and token spend as eval metrics, add release-gate budget
**C** - Add deterministic trajectory assertions on permitted tools and writable file paths

**Explanation:** Track metrics (A). Add trajectory assertions (C).

---

## Question 53: Fennel Energy - Progressive Rollout Controls
**Scenario:** Fennel Energy runs a customer support agent that handles billing disputes and outage reports for its residential utility customers, calling internal account and ticketing tools. The team has drafted a revised system prompt and will roll it out progressively. Last quarter, a prompt change that was ramped on a set calendar went unreviewed until full traffic, and a regression in tool-call formatting reached most customers before anyone noticed. Staff-only testing has also proven unrepresentative, since staff rarely phrase requests the way customers do. Fennel's incident review also found that users who were moved between prompt versions mid-conversation received contradictory instructions, and that the old and new groups were too uneven to compare. Which TWO controls most reduce risk during the progressive rollout?

**Options:**
A) Ramp traffic from 5% to 25% to 50% to 100% on a fixed weekly calendar, reviewing dashboards once the final step completes.
B) Bucket users by a deterministic hash of user or session ID, holding each conversation on one prompt version and keeping cohorts comparable.
C) Run the new prompt for internal staff for four weeks, then switch the full user base in one step after a clean review of the results.
D) Deploy the new prompt to the full user base in the lowest traffic window, keeping the previous version ready to restore by hand.
E) Gate each ramp step on tool-error rate, schema-validation failures and sampled task success, with the pipeline rolling back on a breach.

**Correct Answers:** B, E

**B** - Bucket users by deterministic hash, hold conversation on one version
**E** - Gate each ramp step on metrics, rollback on breach

**Explanation:** Deterministic user bucketing (B). Gate on metrics per step (E).

---

## Question 54: Amber Media - Cache Cost Optimization
**Scenario:** Amber Media runs a fleet of coding agents that maintain its video-processing codebase. The average session reaches 150 turns, and cost per turn climbs steadily as tool results accumulate. Trace review shows that file reads and build commands return full dumps, yet the agent typically uses only a few fields from each, and results older than about ten turns are almost never referenced again. The conversation history is already cached, the hit rate is consistently high, and sessions rarely sit idle long enough for entries to expire. Even so, cache reads dominate the bill, and the prefix read on every turn keeps growing. The team does not want to reduce the number of turns or pay higher cache-write prices. Which TWO changes lower fleet cost most directly?

**Options:**
A) Add several cache breakpoints through the history, splitting it into segments that are read at the cached rate each turn.
B) Use context editing to clear older tool results in large batches at a high trigger threshold, keeping only the latest few.
C) Switch to the 1-hour cache TTL, keeping the cached history valid across pauses and lowering the read charge per turn.
D) Make tools return only the fields the agent uses, filtering large outputs in the tool layer before they reach the context.
E) Set the cache breakpoint on the system prompt alone, caching only that static block and leaving the history uncached.

**Correct Answers:** A, D

**A** - Add several cache breakpoints through history
**D** - Make tools return only fields agent uses, filter in tool layer

**Explanation:** Multiple breakpoints (A). Filter tool outputs (D).

---

## Question 55: Ember Housing - Failure Localization
**Scenario:** Ember Housing runs a support agent for tenants and landlords that retrieves chunks from uploaded lease and inspection documents before generating replies. Its triage dashboard shows a 94% overall pass rate, and the weekly report has been signed off on that figure. Reviewers sampling failed cases find that nearly all of them come from a handful of property-management customers, whose documents use a different file layout from everyone else's. Nothing in the agent's configuration changed during the failing period, and reruns of the same failing cases give the same failures each time. Leadership wants the origin of the failures identified before anyone edits the prompt or the pipeline. Which TWO steps best localize the origin?

**Options:**
A) Rerun the evaluation on a larger sample from the whole customer base, then recheck whether the overall pass rate holds near 94%.
B) Break failures down by customer and document source, then compare retrieved chunks and parsed text across affected and unaffected customers.
C) Inspect the parser's raw output for documents from the affected customers, then confirm the text was extracted intact from their file format.
D) Tune the sampling temperature per customer, then rerun the affected customers' cases to see whether their answers stabilize and pass.
E) Add per-customer guidance to the system prompt describing their file layout, then retest the affected customers' cases with the new prompt.

**Correct Answers:** B, C

**B** - Break failures by customer and document source, compare across affected/unaffected
**C** - Inspect parser raw output for affected customers

**Explanation:** Break down by customer (B). Check parser output (C).

---

## Question 56: Ember Utilities - Retry Strategy
**Scenario:** Ember Utilities runs a customer-billing assistant on Claude, reached through an internal gateway that retries every non-200 response up to 5 times against the same model. During a recent review, the platform team found that a large share of retry attempts were wasted: some failures came back identically on every attempt, and the request IDs in the logs showed the same payloads and the same credential being resubmitted unchanged each time. Other failures were intermittent; they cleared after a short wait, or the response said how long to wait, and there was no sign the request itself was at fault. The team wants to stop the wasted attempts without dropping resilience for transient problems, and the model must not change. Which THREE failures should still be retried with backoff against the same model?

**Options:**
A) Responses with 413 request too large status for an oversized payload, retried a few times with a doubling delay between attempts.
B) Responses with 401 authentication error status from a revoked key, retried with backoff and jitter until the credential check passes.
C) Responses with 429 rate-limit status that include a retry-after header, retried after waiting at least the stated interval.
D) Responses with 500 internal error status, retried with backoff a bounded number of times and reported with the request ID if it persists.
E) Responses with 529 overloaded status during a capacity spike, retried with exponential backoff and a cap on the number of attempts.
F) Responses with 400 invalid request status for a prompt past the context window, retried with exponential backoff up to a fixed limit.

**Correct Answers:** C, D, E

**C** - 429 with retry-after header
**D** - 500 internal error status
**E** - 529 overloaded status

**Explanation:** 429 with retry-after (C). 500 transient (D). 529 overload (E). NOT: 401 (won't fix), 413 (won't fix), 400 (won't fix).

---

## Question 57: Quarry Robotics - AI Code Review Blocking
**Scenario:** Quarry Robotics runs fleet-control software for warehouse robots, and every merge to its production repository currently needs a human review. After four weeks of running an AI code reviewer in shadow mode, the team adjudicated 310 AI findings: 190 were also raised by human reviewers, 40 were valid issues humans missed, and 80 were noise. Humans also raised 90 valid issues the AI never flagged, mostly design and concurrency problems. The adjudication logs show the noise clustered in a few categories, such as naming and style, while the input-validation and resource-leak categories had almost no false positives. Engineering leadership says a wrongly blocked merge delays robot firmware releases and erodes trust in the tool, but a defect reaching the fleet is costly. Which decision best fits this evidence?

**Options:**
A) Block on findings that a human reviewer also raised, keep findings only the AI raised advisory, and keep human review in the loop.
B) Block on finding categories with high adjudicated precision, keep the remaining categories advisory, and keep a human reviewer on each merge.
C) Block merges on the full set of AI findings at its 74% precision, drop the advisory tier, and cut human review to a sampled spot check.
D) Keep the AI advisory until its recall matches human reviewers, then block on the full set of findings and keep human review as required.

**Correct Answer:** B

**B** - Block on finding categories with high adjudicated precision, keep others advisory, keep human reviewer

**Explanation:** Block only on high-precision categories.

---

## Question 58: Willow Utilities - Risk-Appropriate Controls
**Scenario:** Willow Utilities runs an internal agent in production that reads wiki pages, drafts a weekly summary, and can post to one Slack channel seen by 40 employees. Any employee can edit the wiki, and some pages contain pasted customer account details or text of unknown origin. A weekly run makes about 30 read calls and a single Slack post, which all 40 people see the moment it is sent. Security policy requires that controls on tool use be enforced outside the model, not left to instructions. The proposal adds an input classifier, approval on every call, a sandbox, and a PII redactor. In the pilot, reviewers called it unusable because they had to approve dozens of routine prompts per run. Which design fits the risk profile?

**Options:**
A) Keep the four proposed layers, run the input classifier asynchronously after each model response, and shorten the approval prompts.
B) Keep the input classifier and PII redactor, let the agent post summaries to Slack directly, and review the channel after posting.
C) Replace the layers with one system prompt covering PII, channel rules and tool limits, and test it on twenty adversarial examples.
D) Auto-allow read-only tools inside a network-restricted sandbox, redact PII from drafts, and require approval for the Slack post alone.

**Correct Answer:** D

**D** - Auto-allow read-only tools in sandbox, redact PII from drafts, require approval for Slack post

**Explanation:** Risk-based: read-only auto-allowed, PII redacted, only Slack post needs approval.

---

## Question 59: Fennel Logistics - Grounding Traceability
**Scenario:** Fennel Logistics runs a production research assistant that helps customs analysts answer tariff questions from retrieved regulatory documents, and it cites sources in its answers. A customer disputes one answer, and the team cannot show which passage supported it. Investigators found that the document library is re-indexed nightly, so today's corpus no longer matches what existed when the answer was given. Request logs currently hold only the request id, latency, and token counts. Analysts can see source names written in the answer text, but the compliance lead will not accept those as evidence because nobody can verify them. Retrieval quality dashboards look healthy, and the team does not want to change retrieval behavior now. Select TWO changes that best make grounding traceable after the fact.

**Options:**
A) Raise retrieval top-k from 5 to 20 and rerank the candidates, giving the model more passages to draw on per request.
B) Publish the daily average relevance score of retrieved chunks as a metric, and alert when it falls below a threshold.
C) Store the citation spans returned with each answer as a structured log event, mapped to document id and offsets.
D) Record the ids and versions of the documents placed in each request's context, keyed by the response's request id.
E) Add a system prompt rule telling the model to name the source document next to each claim in its answer text.

**Correct Answers:** C, D

**C** - Store citation spans with each answer as structured log event
**D** - Record document IDs and versions in context, keyed by request ID

**Explanation:** Store citation spans (C). Record document IDs/versions (D).

---

## Question 60: Indigo Retail - Tenant-Specific Failure
**Scenario:** Indigo Retail runs a multi-tenant customer-support agent platform, and its new search tool shipped to all tenants last week. Cohort analysis of production traces shows runs combining tenant Acme with the new search tool failed 9 times out of 25 (36%), against a 3% baseline. Acme sends a few hundred runs a day, so many more traces matching that combination can be pulled from the trace store within hours. Failures are still occurring. Several other tenants rely on the tool for order lookups under contractual response times, and a rollback would remove it for all of them. The weekly failure report is five days away. An engineer proposes disabling the tool for every tenant now. What should the team do first?

**Options:**
A) Hold the decision until the weekly report, then compare failure rates across tenants before treating the Acme cohort as real.
B) Gather more Acme runs that use the tool and put an interval on the failure rate, then choose how widely to restrict the tool.
C) Add a per-tenant, per-tool alert at a 30% failure rate over a one-day window, then review the resulting pages as they arrive.
D) Roll the tool back for the full tenant base then investigate the Acme failures once the platform is back at baseline.

**Correct Answer:** C

**C** - Add per-tenant, per-tool alert at 30% failure rate over one-day window

**Explanation:** Per-tenant alert allows targeted investigation without full rollback.

---

## KEY PATTERNS TO REMEMBER

### Error Handling
- **429 with retry-after** → Retry after waiting
- **500/529** → Retry with backoff
- **401/413/400** → Do NOT retry (won't fix)
- **Refusal** → Do NOT retry, re-route or re-prompt

### Security
- **Irreversible actions** → Deterministic gate OUTSIDE model
- **Secrets in prompts** → Move to tool layer or use short-lived credentials
- **PII** → Tokenize/redact before model or store
- **Approval gates** → Show exact action, not just tool name

### Architecture
- **Too many tools** → Router + specialist agents
- **Parallel conflicts** → File ownership or isolated worktrees
- **Long-running** → Checkpoint + persistent memory
- **Context clearing** → Use cache breakpoint for important data

### Observability
- **Cache issues** → Cache-read share metric
- **Model change** → Replay against pinned snapshot + check model ID in metadata
- **Failure localization** → Read each hop in multi-agent, check if tools/retrieval correct
- **Bias detection** → Check agreement per generator, use different model family

### Evaluation
- **Judge calibration** → Cross-tabulate against humans, compute precision/recall
- **Coverage gap** → Sample from production stratified by intent
- **Eval extension** → Add trajectory assertions, track metrics
- **Online vs offline** → Online reveals unforeseen failures, measures under production conditions

### Cost & Latency
- **Binding constraint** → Identify if requests vs tokens vs batch economics
- **TTFT issue** → Smaller model for routing, stream immediately
- **Cache cost** → Multiple breakpoints, filter tool outputs
- **Batching** → Group items to reduce request count

### Incident Response
- **Prod failing** → Roll back FIRST, then investigate
- **Unattended agent** → External dead-man's switch, workflow-level notification
- **Circuit breaker** → Open on error-rate, fail fast, probe with trials
- **Progressive rollout** → Deterministic user bucketing, gate on metrics per step

### Fleet Operations
- **Git worktrees** → Each has own working dir/index, shares object DB, branch in only one at a time
- **AI code review** → Block only on high-precision categories
- **Risk-based controls** → Auto-allow low-risk, approve high-risk
- **Parallel agents** → File ownership or isolated worktrees to prevent conflicts

---

## DOMAIN DISTRIBUTION

| Domain | Questions |
|--------|-----------|
| 1: Agent Architecture | 10, 14, 15, 16, 17, 27 |
| 2: Integration & Reliability | 1, 2, 6, 7, 11, 12, 22, 23, 28, 29, 31, 33, 38, 50 |
| 3: Observability | 13, 18, 24, 30, 34, 35, 36, 37, 59 |
| 4: Debugging | 19, 27, 55, 56 |
| 5: Evaluation | 9, 25, 26, 40, 41, 43, 44, 46, 51, 52 |
| 6: Cost & Latency | 22, 24, 48, 54 |
| 7: Security | 3, 4, 11, 17, 23, 32, 34, 39, 49, 58 |
| 8: Fleet Operations | 14, 16, 42, 53, 57 |

---

## SCORE YOURSELF

- **54-60 correct**: Excellent preparation, ready for exam
- **45-53 correct**: Good, review missed domains
- **36-44 correct**: Needs more study, focus on weak areas
- **Below 36**: Significant gaps, comprehensive review needed

---

## ⚡ QUICK MEMORY TRIGGERS (Scenario → Immediate Action)

### Error Handling
- **429 error** → Back off with exponential backoff + jitter, then retry
- **429 with retry-after header** → Wait the stated interval, then retry
- **500 internal error** → Retry with backoff, bounded attempts
- **529 overloaded** → Retry with exponential backoff, cap attempts
- **Safety refusal** → Do NOT retry; re-route or re-prompt
- **Context window stop (400)** → Do NOT retry; compact context or truncate
- **401 authentication error** → Do NOT retry; fix credential
- **413 request too large** → Do NOT retry; reduce payload size
- **Tool failure** → Check if tool is down vs returned wrong data
- **Intermittent failures** → Retry with backoff
- **Identical failures on retry** → Do NOT retry; won't succeed

### Production Incidents
- **Prod system failing** → Roll back FIRST, then investigate
- **Quality dropped after model update** → Track quality metric per cohort (drift detection)
- **Non-deterministic failure (1 in 20 fails)** → Analyze by cohort, not single trace
- **Multi-agent partial failure** → Harness must distinguish missing from empty
- **Error volume rising despite retries** → Classify failure type before retrying
- **Agent failed unnoticed** → Add workflow-level notification + external dead-man's switch
- **Pool exhaustion from retries** → Circuit breaker to fail fast

### Security
- **Irreversible action needed** → Use deterministic gate OUTSIDE model
- **Prompt injection suspected** → Remove capability, not just instructions
- **Private data + untrusted input + egress** → Dangerous trio = exfiltration risk
- **Secrets management** → Use workload identity federation, not static keys
- **PII in transcripts/logs** → Tokenize/redact before storage
- **PII in tool results** → Redact in telemetry pipeline before export
- **Approval gates** → Show exact action (domain, payload), not just tool name
- **Read-only tools** → Auto-allow in sandbox, no approval needed
- **Risk-based blocking** → Strict on high-risk (money-moving), soft on low-risk (info)
- **Secret in prompt** → Move to tool layer or use short-lived credential
- **Shared token** → Use per-user OAuth token for scoped access

### Architecture
- **Too many tools (>40, errors >10%)** → Router + specialist agents
- **Tool selection errors rising** → Split by domain, add router
- **Stateless one-shot agent** → `persistSession: false`
- **Long-running agent forgetting constraints** → Checkpoint + persistent memory
- **Context limit approaching, cost rising** → Compact + persistent memory
- **Parallel agents editing same file** → File ownership or isolated worktrees
- **Git worktrees** → Each has own working dir/index, shares object DB, branch in only one at a time
- **Multi-agent cost justification** → Measure parallelizable tasks + cost at same quality
- **Framework evaluation** → Must expose prompts/responses, support step replacement
- **Durable execution** → Resume saved session with larger max-turns, re-verify

### Observability
- **Latency normal but users complain "slow"** → TTFT issue → use streaming
- **Quality complaints but dashboards normal** → Add quality metric per cohort
- **Zero-data-retention needed** → Capture spans/metadata WITHOUT content
- **Cache hit rate low** → Diagnose cache strategy
- **After model update, behavior changed** → Drift detection
- **Cache read share dropped** → Prompt change broke cache warmup
- **Model change detection** → Replay against pinned snapshot + check model ID in metadata
- **High-cardinality metrics (session/user)** → Move to span/log attributes
- **Audit trail missing** → Add request ID + correlation ID
- **Failure localization** → Check if tools/retrieval correct vs model output

### Evaluation
- **Judge disagreeing with humans** → Calibrate against human labels
- **Judge prefers second option** → Position bias → randomize order
- **Eval suite 100% pass** → Saturation or contamination → refresh
- **Introduce AI code review** → Shadow mode → calibrate → gate
- **Judge rates own outputs higher** → Check agreement per generator, use different model family
- **Coverage gap** → Sample from production traffic stratified by intent
- **Biased sampling** → Weight by inverse retention probability
- **Eval extension** → Add trajectory assertions, track metrics
- **Online vs offline evaluation** → Online reveals unforeseen failures, measures under production conditions
- **Learning loop** → Convert action items to monitors and evals

### Cost & Latency
- **Cost up, traffic flat** → Measure tokens per request + cache hit rate
- **Users say "slow" but total latency OK** → TTFT → streaming
- **Need to reduce cost** → Model cascade (cheap first, fallback to expensive)
- **Batch processing appropriate** → For latency-tolerant work
- **Dominant cost driver unknown** → Measure first (tokens, API calls, compute)
- **Binding constraint** → Identify if requests vs tokens vs batch economics
- **TTFT requirement** → Smaller model for routing, stream immediately
- **Cache cost high** → Multiple breakpoints, filter tool outputs
- **Rate limit binding** → Group items to reduce request count
- **Context clearing losing important data** → Cache breakpoint on important results

### Fleet Operations
- **Parallel coding agents** → Git worktrees
- **AI code review introduction** → Shadow mode first
- **Unattended agents** → Stronger guardrails + monitoring
- **Merge conflicts from parallel agents** → File ownership or isolated worktrees
- **Org-wide config** → Centralized + MCP allowlists
- **AI code review blocking** → Block only on high-precision categories
- **Risk-based controls** → Auto-allow low-risk (read-only), approve high-risk (Slack post)
- **Progressive rollout** → Deterministic user bucketing, gate on metrics per step
- **Eval gate design** → Stratified smoke tier on PR, full suite on merge
- **Tenant-specific failure** → Per-tenant alert before full rollback

### Retrieval
- **Citations don't support claims** → Chunking issue (claim separated from qualifier)
- **Near-duplicate chunks returned** → Add reranking + hybrid search
- **Agentic vs RAG decision** → Agentic = flexible/costly; RAG = predictable/static
- **Grounding needed** → Cite sources, declare uncertainty, expose confidence
- **Uncovered topics** → Add test cases where passages lack answer
- **Chunking without context** → Prepend LLM-generated context (company, filing, period)
- **Grounding traceability** → Store citation spans + document IDs/versions
- **Wrong filings retrieved** → Add context to chunks with prompt caching

### Capacity & Throughput
- **Static concurrency causing 429s** → Dynamic concurrency based on rate-limit headers
- **Backfill consuming chat capacity** → Priority queue for chat, isolate backfill in own pool
- **Backfill latency-tolerant** → Send through Message Batches API
- **Rate limit binding constraint** → Batch items to reduce request count
- **Pool exhaustion from retries** → Circuit breaker

### Common Traps (What NOT to do)
- **"Retry everything"** → WRONG (refusals don't succeed on retry)
- **"Better prompts" for security** → WRONG (enforce outside model)
- **"Most thorough option"** → WRONG (pick right one under constraint)
- **"Assume Foundations is retested"** → WRONG (it's assumed, not repeated)
- **"Guardrails = filtering only"** → WRONG (includes sandboxing, gates, least privilege)
- **"Forget unscored items"** → WRONG (answer all 70)
- **"Increase retry count" for refusals** → WRONG (won't help)
- **"Larger model" for tool selection** → WRONG (still has same tool list)
- **"Store full content" for zero-data-retention** → WRONG (violates policy)
- **"Lower gate threshold" for poor judge** → WRONG (fix the judge)
- **"MDM file" for cloud sessions** → WRONG (use server-managed settings)
- **"Prompt instruction" for PII** → WRONG (redact in pipeline)
- **"401/413/400" retry** → WRONG (won't fix credential/size/validity)

Good luck on December 22nd!
