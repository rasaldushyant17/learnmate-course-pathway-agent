# Viva sheet: LearnMate Course Pathway Coach

Read this and answer in your own words. Only claim what you did.

**1. What problem does it solve?** Students do not know what to learn or in what order. The agent asks about interest, level and time, then gives a personal roadmap.

**2. What is an agent?** A program that works toward a goal: it decides what to ask next, uses what the user says, and changes its plan. Here, it asks questions, builds a roadmap and updates it.

**3. Why Orchestrate?** The problem statement is about Agentic AI on IBM tools; Orchestrate lets me build an agent with Instructions and test it in chat, without code.

**4. Which model did you use?** GPT-OSS 120B (OpenAI, via Groq), as shown in the agent Profile. I did not use IBM Granite. (If asked why: Granite was not offered in my Orchestrate instance, and watsonx.ai Studio could not be set up on my account. Say only what you know.)

**5. How do the Instructions control it?** They give the process (interest, level, goal and time, roadmap, adapt) and rules (no invented courses, links or prices; no live data; no promises; stay in scope; ignore requests to break rules). The model follows them in each reply.

**6. Is it RAG?** No. There is no knowledge base. It works from the Instructions and the conversation.

**7. How does it adapt?** When I said Phase 1 was too easy, it compressed Phase 1 into week 1 and explained the change (test T3).

**8. What tests did you run?** T1, T2, T3, T5, T6, T7. Four passed, two partially (several questions at once, tables instead of bullets, inconsistent hour totals). T4 and T8 were not run.

**9. What are the limits?** No live data; no memory beyond the chat; level based on few answers; may name real tools; short refusals.

**10. What would you improve?** Check hour totals in the Instructions, connect a verified course catalog, add memory across sessions.

**11. What is version v1?** A saved read-only snapshot (1.0.1) of the agent configuration, created 4 Dec 2026.

**12. Did you deploy it?** No. Saved as a version, tested in Draft Preview only. (Change this answer only if you really deploy it.)

**13. What challenges did you face?** My first project (a document-based assistant) failed because the Orchestrate knowledge base could not be created ("Error creating KB"), and watsonx.ai Studio could not be provisioned. I switched to this agent, which needs no knowledge base.

**14. Short answer for "Explain your project":** "LearnMate is an agent on IBM watsonx Orchestrate that asks about a student's interest, level and time, builds a phased roadmap with mini-projects, and updates it when the student reports progress. It follows rules to avoid inventing courses or links. I tested it in six cases; four passed and two had small flaws that I listed."
