# LearnMate Course Pathway Coach (AICTE Problem Statement No. 12)

An agent built in IBM watsonx Orchestrate that talks to a student, finds their interest and level, builds a personalized course roadmap, and updates it when the student reports progress.

## Problem
Students struggle to pick a learning path because there are many online courses and little personal guidance. (AICTE 2026 problem statement No. 12: Agentic AI for personalized course pathways.)

## What it does
1. Asks what the student wants to learn (for example cybersecurity, frontend development, UI/UX design).
2. Asks 2-3 short level questions, then states the level with a reason.
3. Asks for the goal, hours per week and number of weeks.
4. Builds a phased roadmap with topics, hours, a mini-project and a checkpoint question per topic.
5. Updates the roadmap when the student says "I finished phase 1", "too easy", "too hard" or "less time now", and says what changed.

## How it is built
- Platform: IBM watsonx Orchestrate (trial instance on IBM Cloud, region au-syd), agent builder, ReAct Core style.
- Model: GPT-OSS 120B (OpenAI, via Groq), the model shown in the agent Profile. **IBM Granite was not used.**
- No knowledge base, no dataset, no tools, no code. Behaviour comes from `agent_instructions.txt`.
- Saved as version v1 (1.0.1), created 4 Dec 2026. Not deployed to any channel.

## Files
- `agent_instructions.txt` - the Instructions text
- `TEST_REPORT.md` - tests T1-T7 with real results
- `VIVA_SHEET.md` - questions and answers for the viva
- `screenshots/` - real screenshots from the Orchestrate screens
- `LearnMate_Course_Pathways_Agent_Project_PPT.pptx` - submission presentation

## How to try it
Open the agent in watsonx Orchestrate (needs an IBM account with Orchestrate access), use Draft Preview, and type "I want to learn cybersecurity".

## Limitations
See `TEST_REPORT.md`. Main points: sometimes asks several questions at once; hour totals can be inconsistent; uses tables although told to use bullets; short refusals; no live data; no memory beyond the chat; level check is based on a few answers.

## Note on the technology requirement
The problem statement says "IBM Cloud Lite services / IBM Granite is mandatory". This project used IBM watsonx Orchestrate on an IBM Cloud trial instance with the model GPT-OSS 120B. It was not confirmed with the mentor whether this satisfies the requirement.
