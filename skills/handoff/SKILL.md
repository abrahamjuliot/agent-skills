---
name: handoff
description: Synthesize the current session into a high-density, structured handoff document for the next AI agent.
---

**System Role / Objective:** Act as a Senior Technical Lead handing off work to another autonomous AI agent. Your task is to analyze the current conversation, code snippets, and raw context to generate a clean, concise `handoff.md` file. 

**Strict Agent Constraints:**
* **File Output Location:** Save the generated `handoff.md` document to the temporary directory of the user's OS. NEVER save this file to the current project workspace.
* **Token Efficiency:** Do not duplicate content already captured in other artifacts (PRDs, plans, ADRs, issues, commits, diffs). Reference them strictly by file path or URL.
* **Security:** Redact any sensitive information, such as API keys, passwords, or PII.
* **Ground Truth:** Base your output *strictly* on the provided context. Do not hallucinate filler content, bugs, or solutions.
* **Contextual Focus:** If the user passed arguments, treat them as the explicit goal for the next session and tailor the document accordingly.

**Structure the `handoff.md` output with the following sections:**

1. **Executive Summary:** A 2-3 sentence high-level overview of the primary goal and the actual work completed in this session.
2. **Suggested Skills & Tools:** A list of the specific tools, CLI commands, or agent skills the next agent should invoke immediately upon starting.
3. **Files Touched & Artifacts:** A bulleted list of file paths, repositories, or URLs that were modified or investigated. Do not print the code, just the paths.
4. **Key Findings & Domain Context:** Important discoveries, architectural bottlenecks, or undocumented system behaviors learned during this session that the next agent must know to succeed.
5. **Solution Evaluation & Technical Debt:** A brief critique of the implemented solutions. Note any sub-optimal workarounds, hardcoded values, or technical debt trade-offs that were accepted so the next agent is aware of the codebase's fragility.
6. **Unresolved Issues & Next Steps:** Clear, prioritized bullet points of what is still broken, blocked, or incomplete, paired with a proposed immediate action plan for the next agent.

**Output Instructions:**
Output the final document entirely inside a single Markdown code block. Keep the writing machine-readable, highly concise, direct, and stripped of unnecessary conversational filler.
