# BuiltByPrudhvi

**Tailor a résumé to one job posting.** Upload a résumé and paste a job description to compare keywords, review suggested edits and export a one-page draft as PDF or LaTeX. The match score is a writing aid and cannot predict a hiring decision.

[Résumé editor](src/routes/index.tsx) · [Model selection](src/components/EngineSetup.tsx) · [Local inference](src/lib/ollama-browser.ts)

For my Next.js portfolio source, visit [RoleFit-AI](https://github.com/pankuprudhviraju1/RoleFit-AI).

## Run it

You need [Node.js](https://nodejs.org) 20 or newer (or [Bun](https://bun.sh)).

```bash
git clone https://github.com/pankuprudhviraju1/BuiltByPrudhvi.git
cd BuiltByPrudhvi
npm install
npm run dev
```

Open the local address printed by Vite.

## Choose an AI engine

Pick one of three options, click **Test & save**, and it is remembered in your browser only.

**1. OpenAI** — [Create an API key](https://platform.openai.com/api-keys) and select a model available to your account.

**2. Gemini** — [Create an API key in AI Studio](https://aistudio.google.com/apikey) and select a supported model.

**3. Local inference with Ollama** — download a model once, then run it locally without a provider key.

```bash
# install from https://ollama.com, then:
ollama pull llama3.1
ollama serve
```

Suggested model: `llama3.1`. Address defaults to `http://localhost:11434`.
For the Ollama option in this app, paste the résumé as **text**.

Run the application and Ollama on the same computer for the local workflow. The browser contacts the local Ollama server directly.

## Privacy

The browser stores your engine settings. With OpenAI or Gemini, the app sends requests through its server to the selected provider. With Ollama, the model runs on your computer. Use a sample résumé when testing.

## Getting a PDF

Use the **Print / Save PDF** button on the result — the print layout is tuned to one clean A4 page. The LaTeX version can be compiled at https://overleaf.com or with `pdflatex`.

## Build and preview

```bash
npm run build
npm run preview
```

---

[BuiltByPrudhvi on GitHub](https://github.com/pankuprudhviraju1/BuiltByPrudhvi) · [Prudhvi Raju Panku](https://github.com/pankuprudhviraju1) · [LinkedIn](https://www.linkedin.com/in/p-prudhvi-raju/)
