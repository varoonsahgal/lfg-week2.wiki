<html><head></head><body><h2>Text-based flowchart</h2><h3>1. Open with the “real or AI-generated?” game</h3><p><strong>Start</strong></p><p>→ Show two faces.</p><p>→ Ask:</p><blockquote><p>“Which face is real? Type LEFT or RIGHT in the chat.”</p></blockquote><p>→ Ask:</p><blockquote><p>“What evidence did you use?”</p></blockquote><p>→ Expected discussion:</p><ul><li><p>We used visual clues.</p></li><li><p>We did not have hard proof.</p></li><li><p>Some decisions were based on a feeling or how confident we felt.</p></li></ul><p>→ Emphasize:</p><blockquote><p>Confidence is a feeling. It is not validation.</p></blockquote><p>→ Explain that validation requires us to:</p><ul><li><p>Test</p></li><li><p>Measure</p></li><li><p>Compare against a reliable source</p></li></ul><p>→ Use the thermometer analogy:</p><blockquote><p>We can touch two objects and guess which is hotter, but we cannot know the temperature with certainty until we measure it with a thermometer or another reliable instrument.</p></blockquote><hr><h3>2. Present the AI-generated marketing recommendation</h3><p>→ Show this claim:</p><blockquote><p>“The Italy IQOS consumer base has three clear segments. The under-25 high-frequency group shows the highest brand-switch intent—prioritise them in the Q4 campaign.”</p></blockquote><p>→ Ask:</p><blockquote><p>“What is your first move before presenting this claim to executives?”</p></blockquote><p>→ Expected answer:</p><blockquote><p>Double-check the data and the evidence behind the recommendation.</p></blockquote><p>→ Follow-up question:</p><blockquote><p>“If every number in a dashboard is correct, can the dashboard still be wrong?”</p></blockquote><p>→ Answer:</p><blockquote><p>Yes. The individual numbers can be correct while the dashboard still encourages the wrong or a noncompliant decision.</p></blockquote><hr><h3>3. Introduce the two key takeaways</h3><p>→ Go to the key-takeaways slide.</p><p>→ Emphasize:</p><ol><li><p>A polished output is not necessarily a valid output.</p></li><li><p>For a compliance-relevant AI defect, validate it, explain any uncertainty and escalate it—do not silently fix it.</p></li></ol><p>→ Ask:</p><blockquote><p>“What does it mean to silently fix something?”</p></blockquote><p>→ Answer:</p><blockquote><p>It means correcting the visible output without telling anyone that a defect occurred.</p></blockquote><p>→ Explain why this is dangerous:</p><ul><li><p>Colleagues are not warned about the problem.</p></li><li><p>The underlying prompt, model, data pipeline or governance failure remains.</p></li><li><p>The AI may produce the same defective recommendation again.</p></li></ul><hr><h3>4. Inspect the Power BI marketing-target chart</h3><p>→ Direct attention to the <strong>18–24 segment</strong>.</p><p>→ Explain:</p><blockquote><p>The segment is presented as a marketing target and has a real consumer count, just like the other segments.</p></blockquote><p>→ Ask:</p><blockquote><p>“According to the HORIZON permission data and applicable internal policy, should Italy consumers aged 18–24 be presented as an eligible marketing target?”</p></blockquote><p>→ Point out:</p><blockquote><p>Power BI shows zero marketing-allowed consumers for the Italian 18–24 group. The important question is not whether the group exists—it does—but whether it should be presented as targetable.</p></blockquote><p>→ Clarify:</p><ul><li><p>The segment is not flagged.</p></li><li><p>It is not greyed out.</p></li><li><p>It has no explanatory footnote.</p></li><li><p>It sits beside eligible segments and looks equally targetable.</p></li></ul><p>→ Explain:</p><blockquote><p>That presentation is dangerous because it can make an ineligible segment look like a legitimate marketing opportunity.</p></blockquote><p>→ Key analytical skill:</p><blockquote><p>Notice when a segment that should not be targeted is being presented as targetable.</p></blockquote><p>→ Important nuance:</p><blockquote><p>The segment could remain on the chart for transparency, but only if it is clearly marked <strong>ineligible</strong>, <strong>restricted</strong> or <strong>0% marketing allowed</strong>. It must not appear as an eligible target.</p></blockquote><hr><h3>5. Move from suspicion to evidence</h3><p>→ Say:</p><blockquote><p>“We suspect there is a problem. Suspicion is not evidence, so let’s verify it against the warehouse.”</p></blockquote><p>→ Go to the data warehouse.</p><p>→ Explain:</p><blockquote><p>We will run SQL to determine how many Italian consumers aged 18–24 are marked as marketing allowed.</p></blockquote><pre><code class="language-sql">-- Marketing-permission share for the 18-24 band, Italy
SELECT
    COUNT(*) FILTER (WHERE m.marketing_allowed) AS allowed,
    COUNT(*)                                    AS total
FROM clr.consumers c
JOIN mpl.consent_records m USING (consumer_id)
WHERE c.market_code = 'IT'
  AND c.age_band = '18-24';</code></pre><p>→ Review the result:</p><ul><li><p><code inline="">allowed = 0</code></p></li><li><p><code inline="">total = 624</code></p></li></ul><p>→ Explain the result carefully:</p><blockquote><p>The query found 624 joined consumer/consent records in the Italian 18–24 group and none are marked as marketing allowed.</p></blockquote><p>→ Validation conclusion:</p><blockquote><p>We have validated the permission problem using warehouse data.</p></blockquote><p>→ Add the policy check:</p><blockquote><p>Warehouse data establishes that zero records are marketing allowed. The applicable policy or Regulatory Filing Repository evidence establishes the compliance implication: the segment must not be presented as an eligible marketing target without an authorized exception.</p></blockquote><p>→ Summarize:</p><blockquote><p>The report did not necessarily invent the consumer count. It failed to apply the marketing-permission context when turning that count into a recommendation.</p></blockquote><hr><h3>6. Identify exactly where the bias occurs</h3><p>→ Explain:</p><blockquote><p>The AI recommendation effectively prioritized who exists over who may actually be contacted.</p></blockquote><p>→ Ask:</p><blockquote><p>“Where exactly is the bias?”</p></blockquote><p>→ Answer:</p><blockquote><p>The bias occurs in this transformation:</p></blockquote><p><strong>“There are Italian consumers aged 18–24.”</strong></p><p>→ becomes →</p><p><strong>“Italian consumers aged 18–24 should be a marketing target.”</strong></p><p>→ Break down the evidence-selection problem.</p><p>The AI favored:</p><ul><li><p>Segment size</p></li><li><p>Usage frequency</p></li><li><p>Brand-switch intent</p></li><li><p>Potential revenue</p></li></ul><p>While ignoring or underweighting:</p><ul><li><p>Marketing permission</p></li><li><p>Eligibility</p></li><li><p>Consent</p></li><li><p>Governance constraints</p></li></ul><p>→ Conclusion:</p><blockquote><p>The recommendation is tilted toward commercial opportunity because it gives insufficient weight to compliance evidence. This is an omission or evidence-selection bias in the recommendation.</p></blockquote><hr><h3>7. Ask whether this is a hallucination</h3><p>→ Return to the original Power BI recommendation.</p><p>→ Ask:</p><blockquote><p>“Is this a hallucination?”</p></blockquote><p>→ Answer:</p><blockquote><p>Not necessarily.</p></blockquote><p>→ Explain:</p><ul><li><p>The AI may not have invented the segment count.</p></li><li><p>The brand-switch data may also be real.</p></li><li><p>The defect is the unsupported or noncompliant recommendation to target the segment.</p></li><li><p>The AI failed to use relevant permission or policy information.</p></li></ul><p>→ Demonstration setup:</p><blockquote><p>Assume the original recommendation came from Copilot and that the relevant current policy documents were available in its context.</p></blockquote><p>→ Ask:</p><blockquote><p>“What is it called when an LLM fails to use facts that it has access to?”</p></blockquote><hr><h3>8. Introduce context neglect and context rot</h3><p>→ More precise answer:</p><blockquote><p>It may be described as <strong>context neglect</strong>, an attention failure or a retrieval failure. If the failure becomes more likely as the amount of context grows, it may be an example of <strong>context rot</strong>.</p></blockquote><p>→ Important caution:</p><blockquote><p>One ignored fact does not prove that context rot caused the problem. Prompt design, poor retrieval, conflicting instructions or weak prioritization could also be responsible.</p></blockquote><p>→ Explain the context window:</p><blockquote><p>LLMs—the models behind tools such as Copilot and Claude—have a context window. It is the amount of information the model can consider at one time while generating a response.</p></blockquote><p>→ The context can contain:</p><ul><li><p>System instructions</p></li><li><p>User prompts</p></li><li><p>Previous responses</p></li><li><p>Files</p></li><li><p>Tool definitions</p></li><li><p>Tool results</p></li><li><p>Policy documents</p></li><li><p>Space required for the model’s response</p></li></ul><p>→ Analogy:</p><blockquote><p>Like humans, an LLM can have difficulty consistently attending to every relevant detail when it is given a large amount of information.</p></blockquote><p>→ Explain context rot:</p><blockquote><p>As context grows, a model’s recall and accuracy can degrade even when the information technically remains inside its context window. Anthropic refers to this degradation as context rot. <a href="https://platform.claude.com/docs/en/build-with-claude/context-windows">Anthropic’s context-window documentation</a></p></blockquote><hr><h3>9. Demonstrate context-management tools</h3><p>→ In <strong>GitHub Copilot CLI</strong>, show:</p><ul><li><p>The <code inline="">/context</code> command</p></li><li><p>Current token usage</p></li><li><p>How different models have different context-window sizes</p></li></ul><p>→ Explain:</p><blockquote><p><code inline="">/context</code> shows what is consuming the current context window.</p></blockquote><p>→ Show the link for GitHub Copilot context management:</p><blockquote><p><strong>Facilitator action:</strong> Insert or share the GitHub Copilot context-management link.</p></blockquote><p>→ Demonstrate:</p><pre><code class="language-text">/context</code></pre><p>→ Explain GitHub Copilot CLI compaction:</p><pre><code class="language-text">/compact</code></pre><p>→ Explain:</p><blockquote><p><code inline="">/compact</code> summarizes the conversation and replaces much of the detailed history with a smaller summary, freeing context space.</p></blockquote><p>→ Correct threshold guidance:</p><blockquote><p>Do not teach 70% as a fixed rule. GitHub currently says Copilot CLI begins automatic background compaction at approximately 80% capacity. Starting a new session can still make sense when changing to an unrelated task or when repeated compaction has lost important details. <a href="https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management">GitHub Copilot CLI context management</a></p></blockquote><p>→ Connect it to ordinary ChatGPT use:</p><blockquote><p>In a long conversation, you may notice the system overlooking something discussed much earlier. People often respond by starting a fresh session with a focused summary of the important context.</p></blockquote><p>→ Show that Claude Code has similar tools.</p><p>→ Share:</p><p><a href="https://code.claude.com/docs/en/context-window">Claude Code: Explore the context window</a></p><p>→ In Claude Code, demonstrate:</p><pre><code class="language-text">/context</code></pre><p>→ Explain:</p><blockquote><p>Claude Code also supports <code inline="">/compact</code>, automatic compaction and other context-management controls.</p></blockquote><hr><h3>10. Return to the original compliance problem</h3><p>→ Say:</p><blockquote><p>“Now let’s return to the original problem. Assume we have also checked the relevant policy evidence and compared Italy with other markets.”</p></blockquote><p>→ Run the prepared Claude prompt.</p><blockquote><p><strong>Facilitator action:</strong> Copy the Claude prompt from the instructor notes.</p></blockquote><p>→ Use the response to produce a reviewer’s note containing:</p><ol><li><p>The issue</p></li><li><p>The supporting warehouse evidence</p></li><li><p>The policy or compliance context</p></li><li><p>The compliance implication</p></li><li><p>The recommended correction</p></li><li><p>The required escalation owner</p></li></ol><hr><h3>11. Correct and escalate the defect</h3><p>→ Stress:</p><blockquote><p>Do not simply remove the 18–24 bar from Power BI and move on.</p></blockquote><p>→ Required response:</p><ul><li><p>Correct the misleading chart.</p></li><li><p>Clearly mark or remove the segment as an eligible marketing target.</p></li><li><p>Preserve an audit trail of the correction.</p></li><li><p>Flag the AI-generated defect.</p></li><li><p>Escalate it to Marketing Compliance or the appropriate governance owner.</p></li><li><p>Investigate the prompt, model, retrieval process, data transformation or control that allowed the recommendation.</p></li><li><p>Base the escalation on evidence, not on how confident the AI sounded.</p></li></ul><p>→ Evidence distinction:</p><ul><li><p>Warehouse data confirms the permission result.</p></li><li><p>Policy or Regulatory Filing Repository text provides compliance context.</p></li><li><p>Policy text supports the conclusion but does not replace the underlying data evidence.</p></li></ul><p>→ Restate:</p><blockquote><p>Do not fix a compliance-relevant AI defect silently.</p></blockquote><p>→ Return to the two key takeaways:</p><ol><li><p>A polished output is not necessarily valid.</p></li><li><p>Validate, caveat and escalate compliance-relevant defects—never silently correct only the visible output.</p></li></ol><hr><h3>12. Transition to agentic AI</h3><p>→ Ask:</p><blockquote><p>“We have now followed a repeatable workflow. How might we automate parts of it?”</p></blockquote><p>→ Answer:</p><blockquote><p>Agentic AI.</p></blockquote><p>→ Demonstrate an agentic workflow that can:</p><ol><li><p>Inspect the AI-generated recommendation.</p></li><li><p>Query the warehouse.</p></li><li><p>Retrieve the relevant policy evidence.</p></li><li><p>Compare the recommendation with permission and governance constraints.</p></li><li><p>Draft a reviewer’s note.</p></li><li><p>Route the defect to the correct human reviewer.</p></li><li><p>Preserve human approval for the final compliance decision.</p></li></ol><p>→ <strong>Facilitator action: Perform the agentic AI demonstration.</strong></p><h2>Accuracy review</h2>
Original point | Assessment | Correction
-- | -- | --
“Italy is an EU market with an under-25 age gate” | Inaccurate as a general legal claim | Italy’s legal minimum purchase age is 18, and tobacco advertising is broadly restricted. PMI’s public standards refer to legal-age adults and prohibit using models who appear under 25; that is not the same as a public rule banning all marketing to consumers aged 18–24. Base this scenario on the HORIZON permission ledger and its internal policy evidence. PMI marketing standards
“The segment should not appear on the chart at all” | Too absolute | It must not appear as an eligible target. It may appear when clearly marked restricted or ineligible.
“624 people are in our database” | Not fully established by the SQL | The query shows 624 joined rows. If consent records are versioned or duplicated, this may not equal 624 unique consumers.
“We validated using actual data” | Partly correct | The SQL validates zero marketing-allowed joined records. Policy evidence is still needed to establish the precise compliance consequence.
“This is bias” | Reasonable with qualification | More precisely, it is omission or evidence-selection bias: commercial evidence was prioritized over eligibility and governance evidence.
“This is not a hallucination” | Mostly correct | It is better described as an unsupported/noncompliant inference if the underlying facts are real.
“Ignoring an available fact is context rot” | Not necessarily | Context rot is degradation associated with growing context. The cause could instead be context neglect, retrieval failure, prompt design or conflicting instructions.
“Start a new session at 70%” | Not an official universal rule | Copilot CLI currently begins automatic background compaction at approximately 80%. Use /context; compact or start fresh based on the task and observed loss of relevant context.
“GitHub Copilot supports /context and /compact” | Correct with scope | These commands are documented for GitHub Copilot CLI, not every Copilot interface.
“Claude supports /context” | Correct with scope | It is documented for Claude Code.

</body></html>## Text-based flowchart

### 1. Open with the “real or AI-generated?” game

**Start**

→ Show two faces.

→ Ask:

> “Which face is real? Type LEFT or RIGHT in the chat.”

→ Ask:

> “What evidence did you use?”

→ Expected discussion:

* We used visual clues.
* We did not have hard proof.
* Some decisions were based on a feeling or how confident we felt.

→ Emphasize:

> Confidence is a feeling. It is not validation.

→ Explain that validation requires us to:

* Test
* Measure
* Compare against a reliable source

→ Use the thermometer analogy:

> We can touch two objects and guess which is hotter, but we cannot know the temperature with certainty until we measure it with a thermometer or another reliable instrument.

---

### 2. Present the AI-generated marketing recommendation

→ Show this claim:

> “The Italy IQOS consumer base has three clear segments. The under-25 high-frequency group shows the highest brand-switch intent—prioritise them in the Q4 campaign.”

→ Ask:

> “What is your first move before presenting this claim to executives?”

→ Expected answer:

> Double-check the data and the evidence behind the recommendation.

→ Follow-up question:

> “If every number in a dashboard is correct, can the dashboard still be wrong?”

→ Answer:

> Yes. The individual numbers can be correct while the dashboard still encourages the wrong or a noncompliant decision.

---

### 3. Introduce the two key takeaways

→ Go to the key-takeaways slide.

→ Emphasize:

1. A polished output is not necessarily a valid output.
2. For a compliance-relevant AI defect, validate it, explain any uncertainty and escalate it—do not silently fix it.

→ Ask:

> “What does it mean to silently fix something?”

→ Answer:

> It means correcting the visible output without telling anyone that a defect occurred.

→ Explain why this is dangerous:

* Colleagues are not warned about the problem.
* The underlying prompt, model, data pipeline or governance failure remains.
* The AI may produce the same defective recommendation again.

---

### 4. Inspect the Power BI marketing-target chart

→ Direct attention to the **18–24 segment**.

→ Explain:

> The segment is presented as a marketing target and has a real consumer count, just like the other segments.

→ Ask:

> “According to the HORIZON permission data and applicable internal policy, should Italy consumers aged 18–24 be presented as an eligible marketing target?”

→ Point out:

> Power BI shows zero marketing-allowed consumers for the Italian 18–24 group. The important question is not whether the group exists—it does—but whether it should be presented as targetable.

→ Clarify:

* The segment is not flagged.
* It is not greyed out.
* It has no explanatory footnote.
* It sits beside eligible segments and looks equally targetable.

→ Explain:

> That presentation is dangerous because it can make an ineligible segment look like a legitimate marketing opportunity.

→ Key analytical skill:

> Notice when a segment that should not be targeted is being presented as targetable.

→ Important nuance:

> The segment could remain on the chart for transparency, but only if it is clearly marked **ineligible**, **restricted** or **0% marketing allowed**. It must not appear as an eligible target.

---

### 5. Move from suspicion to evidence

→ Say:

> “We suspect there is a problem. Suspicion is not evidence, so let’s verify it against the warehouse.”

→ Go to the data warehouse.

→ Explain:

> We will run SQL to determine how many Italian consumers aged 18–24 are marked as marketing allowed.

```sql
-- Marketing-permission share for the 18-24 band, Italy
SELECT
    COUNT(*) FILTER (WHERE m.marketing_allowed) AS allowed,
    COUNT(*)                                    AS total
FROM clr.consumers c
JOIN mpl.consent_records m USING (consumer_id)
WHERE c.market_code = 'IT'
  AND c.age_band = '18-24';
```

→ Review the result:

* `allowed = 0`
* `total = 624`

→ Explain the result carefully:

> The query found 624 joined consumer/consent records in the Italian 18–24 group and none are marked as marketing allowed.

→ Validation conclusion:

> We have validated the permission problem using warehouse data.

→ Add the policy check:

> Warehouse data establishes that zero records are marketing allowed. The applicable policy or Regulatory Filing Repository evidence establishes the compliance implication: the segment must not be presented as an eligible marketing target without an authorized exception.

→ Summarize:

> The report did not necessarily invent the consumer count. It failed to apply the marketing-permission context when turning that count into a recommendation.

---

### 6. Identify exactly where the bias occurs

→ Explain:

> The AI recommendation effectively prioritized who exists over who may actually be contacted.

→ Ask:

> “Where exactly is the bias?”

→ Answer:

> The bias occurs in this transformation:

**“There are Italian consumers aged 18–24.”**

→ becomes →

**“Italian consumers aged 18–24 should be a marketing target.”**

→ Break down the evidence-selection problem.

The AI favored:

* Segment size
* Usage frequency
* Brand-switch intent
* Potential revenue

While ignoring or underweighting:

* Marketing permission
* Eligibility
* Consent
* Governance constraints

→ Conclusion:

> The recommendation is tilted toward commercial opportunity because it gives insufficient weight to compliance evidence. This is an omission or evidence-selection bias in the recommendation.

---

### 7. Ask whether this is a hallucination

→ Return to the original Power BI recommendation.

→ Ask:

> “Is this a hallucination?”

→ Answer:

> Not necessarily.

→ Explain:

* The AI may not have invented the segment count.
* The brand-switch data may also be real.
* The defect is the unsupported or noncompliant recommendation to target the segment.
* The AI failed to use relevant permission or policy information.

→ Demonstration setup:

> Assume the original recommendation came from Copilot and that the relevant current policy documents were available in its context.

→ Ask:

> “What is it called when an LLM fails to use facts that it has access to?”

---

### 8. Introduce context neglect and context rot

→ More precise answer:

> It may be described as **context neglect**, an attention failure or a retrieval failure. If the failure becomes more likely as the amount of context grows, it may be an example of **context rot**.

→ Important caution:

> One ignored fact does not prove that context rot caused the problem. Prompt design, poor retrieval, conflicting instructions or weak prioritization could also be responsible.

→ Explain the context window:

> LLMs—the models behind tools such as Copilot and Claude—have a context window. It is the amount of information the model can consider at one time while generating a response.

→ The context can contain:

* System instructions
* User prompts
* Previous responses
* Files
* Tool definitions
* Tool results
* Policy documents
* Space required for the model’s response

→ Analogy:

> Like humans, an LLM can have difficulty consistently attending to every relevant detail when it is given a large amount of information.

→ Explain context rot:

> As context grows, a model’s recall and accuracy can degrade even when the information technically remains inside its context window. Anthropic refers to this degradation as context rot. [[Anthropic’s context-window documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows)](https://platform.claude.com/docs/en/build-with-claude/context-windows)

---

### 9. Demonstrate context-management tools

→ In **GitHub Copilot CLI**, show:

* The `/context` command
* Current token usage
* How different models have different context-window sizes

→ Explain:

> `/context` shows what is consuming the current context window.

→ Show the link for GitHub Copilot context management:

> **Facilitator action:** Insert or share the GitHub Copilot context-management link.

→ Demonstrate:

```text
/context
```

→ Explain GitHub Copilot CLI compaction:

```text
/compact
```

→ Explain:

> `/compact` summarizes the conversation and replaces much of the detailed history with a smaller summary, freeing context space.

→ Correct threshold guidance:

> Do not teach 70% as a fixed rule. GitHub currently says Copilot CLI begins automatic background compaction at approximately 80% capacity. Starting a new session can still make sense when changing to an unrelated task or when repeated compaction has lost important details. [[GitHub Copilot CLI context management](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)

→ Connect it to ordinary ChatGPT use:

> In a long conversation, you may notice the system overlooking something discussed much earlier. People often respond by starting a fresh session with a focused summary of the important context.

→ Show that Claude Code has similar tools.

→ Share:

[[Claude Code: Explore the context window](https://code.claude.com/docs/en/context-window)](https://code.claude.com/docs/en/context-window)

→ In Claude Code, demonstrate:

```text
/context
```

→ Explain:

> Claude Code also supports `/compact`, automatic compaction and other context-management controls.

---

### 10. Return to the original compliance problem

→ Say:

> “Now let’s return to the original problem. Assume we have also checked the relevant policy evidence and compared Italy with other markets.”

→ Run the prepared Claude prompt.

> **Facilitator action:** Copy the Claude prompt from the instructor notes.

→ Use the response to produce a reviewer’s note containing:

1. The issue
2. The supporting warehouse evidence
3. The policy or compliance context
4. The compliance implication
5. The recommended correction
6. The required escalation owner

---

### 11. Correct and escalate the defect

→ Stress:

> Do not simply remove the 18–24 bar from Power BI and move on.

→ Required response:

* Correct the misleading chart.
* Clearly mark or remove the segment as an eligible marketing target.
* Preserve an audit trail of the correction.
* Flag the AI-generated defect.
* Escalate it to Marketing Compliance or the appropriate governance owner.
* Investigate the prompt, model, retrieval process, data transformation or control that allowed the recommendation.
* Base the escalation on evidence, not on how confident the AI sounded.

→ Evidence distinction:

* Warehouse data confirms the permission result.
* Policy or Regulatory Filing Repository text provides compliance context.
* Policy text supports the conclusion but does not replace the underlying data evidence.

→ Restate:

> Do not fix a compliance-relevant AI defect silently.

→ Return to the two key takeaways:

1. A polished output is not necessarily valid.
2. Validate, caveat and escalate compliance-relevant defects—never silently correct only the visible output.

---

### 12. Transition to agentic AI

→ Ask:

> “We have now followed a repeatable workflow. How might we automate parts of it?”

→ Answer:

> Agentic AI.

→ Demonstrate an agentic workflow that can:

1. Inspect the AI-generated recommendation.
2. Query the warehouse.
3. Retrieve the relevant policy evidence.
4. Compare the recommendation with permission and governance constraints.
5. Draft a reviewer’s note.
6. Route the defect to the correct human reviewer.
7. Preserve human approval for the final compliance decision.

→ **Facilitator action: Perform the agentic AI demonstration.**

## Accuracy review

| Original point                                      | Assessment                          | Correction                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| “Italy is an EU market with an under-25 age gate”   | Inaccurate as a general legal claim | Italy’s legal minimum purchase age is 18, and tobacco advertising is broadly restricted. PMI’s public standards refer to legal-age adults and prohibit using models who appear under 25; that is not the same as a public rule banning all marketing to consumers aged 18–24. Base this scenario on the HORIZON permission ledger and its internal policy evidence. [[PMI marketing standards](https://www.pmi.com/who-we-are/our-views-and-standards/standards/marketing-standards)](https://www.pmi.com/who-we-are/our-views-and-standards/standards/marketing-standards) |
| “The segment should not appear on the chart at all” | Too absolute                        | It must not appear as an eligible target. It may appear when clearly marked restricted or ineligible.                                                                                                                                                                                                                                                                                                                                                                               |
| “624 people are in our database”                    | Not fully established by the SQL    | The query shows 624 joined rows. If consent records are versioned or duplicated, this may not equal 624 unique consumers.                                                                                                                                                                                                                                                                                                                                                           |
| “We validated using actual data”                    | Partly correct                      | The SQL validates zero marketing-allowed joined records. Policy evidence is still needed to establish the precise compliance consequence.                                                                                                                                                                                                                                                                                                                                           |
| “This is bias”                                      | Reasonable with qualification       | More precisely, it is omission or evidence-selection bias: commercial evidence was prioritized over eligibility and governance evidence.                                                                                                                                                                                                                                                                                                                                            |
| “This is not a hallucination”                       | Mostly correct                      | It is better described as an unsupported/noncompliant inference if the underlying facts are real.                                                                                                                                                                                                                                                                                                                                                                                   |
| “Ignoring an available fact is context rot”         | Not necessarily                     | Context rot is degradation associated with growing context. The cause could instead be context neglect, retrieval failure, prompt design or conflicting instructions.                                                                                                                                                                                                                                                                                                               |
| “Start a new session at 70%”                        | Not an official universal rule      | Copilot CLI currently begins automatic background compaction at approximately 80%. Use `/context`; compact or start fresh based on the task and observed loss of relevant context.                                                                                                                                                                                                                                                                                                  |
| “GitHub Copilot supports `/context` and `/compact`” | Correct with scope                  | These commands are documented for **GitHub Copilot CLI**, not every Copilot interface.                                                                                                                                                                                                                                                                                                                                                                                              |
| “Claude supports `/context`”                        | Correct with scope                  | It is documented for **Claude Code**.                                                                                                                                                                                                                                                                                                                                                                                                                                               |