# Agent Workflow

This file defines the loop for processing questions in this repository. Follow it exactly when the user says to start the workflow.

## Trigger

When the user says to start the workflow:

1) Read the workflow file.
2) Read `SOURCE_STRUCTURE.md`.
3) Read `zadani.md` and list:
   - questions (slugs) not marked as `DONE -`
   - questions already marked as `DONE -`
4) Wait for the user to choose which questions to process.
5) For each chosen question, complete the work using the root `.md` files as context.
6) After finishing each question, update `zadani.md` with `DONE - <question>`.
