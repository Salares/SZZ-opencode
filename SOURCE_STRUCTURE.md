# Source Structure and Workflow

This document defines the structure and workflow for creating NotebookLM-ready study sources for any given topic. The output is always a set of three Markdown files designed to cover depth, context, and interconnections. The workflow includes validation tests that must be satisfied before a topic is considered complete.

## Goals

- Produce comprehensive study materials for a single topic or question.
- Ensure all required subtopics and terms are covered.
- Provide strong interconnections between concepts for practical learning.
- Generate sources optimized for NotebookLM (slides, study cards, synthesis).
- All source materials must be written in proper Czech.

## Required Output Files

For each topic, create exactly three Markdown files with the following roles:

1. **Deep Study Cheat Sheet**
   - Dense, structured reference with necessary terms, definitions, formulas, key distinctions, pitfalls, and quick examples.
   - Emphasis on fast lookup and clarity.
   - Should cover every required term at least once.

2. **Long-Form Narrative**
   - A cohesive, end-to-end explanation of the topic.
   - Starts from fundamentals and builds to advanced ideas.
   - Includes context, motivation, and practical use cases.
   - Should be written as a single continuous explanation with clear sectioning.

3. **Glossary + Mapping**
   - A list of easy-to-understand terms with short definitions.
   - Each term includes at least one explicit mapping to related concepts, dependencies, contrasts, or applications.
   - Mappings should help a practical learner connect ideas and see how concepts interact.

## Workflow (Must Follow)

### 1) Parse the Topic

- Identify the core question or topic.
- Extract required subtopics and terms (explicit and implicit).
- Capture prerequisites that are needed to understand the main topic.

### 2) Build a Coverage Checklist

- Create a checklist of all required terms and subtopics.
- Mark which file will cover each item (cheat sheet, narrative, glossary).
- No term should be missing from all three outputs.

### 3) Design Interconnections

- For each subtopic, identify at least one connection to another subtopic.
- Add bridges that explain cause/effect, dependencies, tradeoffs, or practical usage.
- Prefer real-world scenarios and simple applications to help practical learners.

### 4) Draft the Three Sources

- **Cheat Sheet**: Write dense, structured bullet or outline format.
- **Narrative**: Write an in-depth, continuous explanation with headings.
- **Glossary + Mapping**: Write terms with short definitions and explicit links.

### 5) Apply Test Cases (Must Pass)

- **Coverage**: every required term appears in all three files.
- **Narrative Length**: at least 3000 words (or higher if specified by the user).
- **Glossary Size**: minimum term count as specified by the user (default 50).
- **Interconnections**: every glossary term includes at least one mapping.
- **Practical Cues**: every major section includes a short application or intuition note.

### 6) Validation and Expansion

- If any test fails, expand the content until all tests pass.
- Verify that every term from the checklist is covered in each output file.
- Ensure the mapping links in the glossary are explicit and clear.

## Default Naming (Adjust per User Request)

- File names use a short, normalized topic slug, not the full question text.
- Example: `teorie_formalnich_jazyku_cheatsheet.md`, `teorie_formalnich_jazyku_overview.md`, `teorie_formalnich_jazyku_glossary.md`.
- `{topic}_cheatsheet.md`
- `{topic}_overview.md`
- `{topic}_glossary.md`

## Folder Structure

- Each question must have its own folder.
- The folder name must match the same short normalized topic slug, not the full question textß.

## Long-Form Writing Method

- For long texts, build content in layers.
- First define clear headlines.
- Then add short introductory text under each headline.
- Then expand depth as needed to fully describe all concepts.

## Naming Conventions

- Use lowercase names without Czech diacritics.
- Example: "Predikátová" becomes "predikatova".

## Formatting Guidelines

- Use consistent headings.
- Keep language clear and unambiguous.
- Avoid unnecessary filler; expand only to add clarity or depth.
- Keep ASCII unless non-ASCII is explicitly required by the topic.
