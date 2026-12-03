---
name: swe202c-obsidian-qa
description: Answer SWE202c (Introduction to Software Engineering) questions by searching and reading notes in the Obsidian vault under `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`. Use this skill whenever the user asks about SWE202c theory, PE/FE exam questions, UML diagrams, SDLC models, NFRs, testing, or AI in coding, or asks to look up SWE202c knowledge in Obsidian. Always verify the planned output for accuracy and completeness before responding, and include exact Obsidian file/folder references for every answer.
---

# SWE202c Obsidian Q&A

Answer SWE202c questions using **only** verified knowledge from the user's Obsidian vault, with a mandatory pre-output verification step and explicit source references.

## Obsidian Knowledge Base Location

Root path: `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`

Subfolders:
- `Modeling Software Systems using UML/` (Use Case Modeling, Use Case Specification, Non-Functional Requirements, Class Diagram relationships, Domain Modeling)
- `Implementation and Testing/` (Software Development Processes, Black Box Testing, White Box Testing, Acceptance Testing, Defensive Programming, Debugging & Configuration Management)
- `Software Design and Project Management/` (Managing Software Development, Software Quality Assurance, Design Patterns, State Machine Diagram, System Analysis and Design)
- `Generative AI in Software Development/` (AI in Software Engineering, Foundations of Generative AI in Software Development)

## Workflow

### 1. Locate & Read Relevant Notes in Obsidian
- Use `obsidian` MCP tools (`vault_list`, `search_simple`, `vault_read`) starting from `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`.
- Read only the relevant notes needed to answer the user's question. Do not guess or rely on memory when the note is available in Obsidian.
- If a topic is not found in `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`, **do not** answer from memory right away: state clearly that the content is not available in the Obsidian `SWE202c` folder, and use `ask_question` (`AskUserQuestion`) to ask the user whether they want you to answer using your own current knowledge instead.

### 2. Draft the Answer
- Structure the answer clearly (headings, bullet points, or tables) to directly address the user's question or exam prompt.
- Ground every definition, rule, and example in the Obsidian notes you read.

### 3. Mandatory Pre-Output Verification Gate
Before sending your final response to the user, check:
1. **Completeness:** Does the output answer every part of the user's question?
2. **Accuracy & No Hallucination:** Are all terms, numbers, and rules directly supported by the Obsidian notes you read?
3. **Clarity:** Is the formatting clean and easy to apply (especially for PE/FE exam answers)?

### 4. Mandatory References
Every response **must** end with a `References (Obsidian SWE202c)` section listing the exact folder/file paths used, for example:
```markdown
## References (Obsidian SWE202c)
- `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/Modeling Software Systems using UML/Use Case Modeling/<file>.md`
- `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/Implementation and Testing/Black Box Testing/<file>.md`
```
