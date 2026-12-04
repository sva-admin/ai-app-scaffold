---
name: ai-app-scaffold
description: >
  Scaffold a working AI application from a one-line idea: RAG pipelines,
  agents, tool-using workflows, chatbots. Chooses a sensible stack, wires the
  pieces, and writes real (not placeholder) code. Trigger on "build an AI
  app", "RAG app", "make a chatbot that", "agent that does X", "AI workflow for",
  "scaffold an LLM app", "build a tool that uses an LLM to", or when the user
  wants a runnable starting point for an AI feature. Inspired by patterns in
  awesome-ai-apps and public-api-lists.
---

# AI App Scaffold

Go from idea to a runnable AI-app skeleton with the right architecture and no
TODO placeholders.

## Step 1. Classify the app
Pick the pattern that fits the task.
- **RAG** answers over the user's documents or data. Use a loader, chunker,
  embeddings, vector store, retriever and an LLM answer with citations.
- **Agent** uses an LLM to plan and call tools. Include tool definitions,
  an agent loop, stopping criteria, verification and memory.
- **Workflow / chain** runs a fixed LLM pipeline (extract, transform,
  format) in deterministic order with typed steps.
- **Chatbot / assistant** adds a conversational UI to one of the above.

## Step 2. Choose the stack (state assumptions, don't over-ask)
Keep the stack small and proven.
- Use Python (LangChain/LlamaIndex) or TS (Vercel AI SDK). Match the
  user's ecosystem if known.
- Start with a local vector store (Chroma/FAISS) unless scale demands more.
- Keep the model provider behind an abstraction. Read keys from env, never hardcode.
- For external data, check public-api-lists for a free API before building a scraper.

## Step 3. Scaffold working code

### Only when the scaffold includes a UI

Before composing a new design, redesign or review, choose one detail specific to the task. In document search, show the supporting passage beside the selected answer.

- **Hierarchy.** Lead with the task. Drop headline pills, repeated eyebrow labels, decorative section numbers and dots between words. Number ordered steps.
- **Layout.** Group with space. Use aligned results instead of boxing everything, adding colored left borders or lining up three matching icon cards.
- **Surface.** Match type and color to the material. Skip default Instrument Serif, cream backgrounds, one italic word for emphasis in a heading, blurred hero glows and decorative dithering.
- **Feedback.** Give buttons verbs, reserving arrows for direction. Skip sparkle icons and scroll fades on every section. Show process state in words instead of pulsing green dots.
- **Copy.** Replace two-word slogans and filler like `quiet` and `real` with instructions. Label mocks. Never invent statistics, mislead about status or make unsupported claims.

Document exceptions only for brief, language, function, evidence or accessibility needs. Preserve exact labels and factual accuracy. Judge visible behavior. Never ban source words or infer authorship from style.

### Core project
Include everything needed to run the project.
- `README.md` with run steps and required env vars.
- `.env.example` (never real keys).
- Working entry point plus the core pipeline implemented with real logic.
- One small example/sample input so `run` produces output immediately.
- Minimal test or a `make demo` / `npm run demo` that proves it works.

No `# TODO: implement` in the critical path. If something genuinely can't be
finished, isolate it behind a clearly-named stub and tell the user.

## Step 4. Verify
Run the demo path (with a dummy/test key or a mock if no key is available) to
confirm it imports and the pipeline executes end to end. Report what ran and
what needs a real API key.

For scaffolded UI only, repeat all checks on the rendered mobile and desktop demo. Test the distinctive detail through input, loading, results and failure. Fix and recheck the same path. For reviews alone, report fixes and retest steps without editing. Mark unseen states unverified.

## Guardrails
- Never put secrets in code or URLs. Use env vars.
- Keep the first version small and working over feature-complete and broken.
- Save the project to the working folder and present the entry files.
