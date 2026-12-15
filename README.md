# AI Engineering · Notes Lab

Interactive revision lab for AI engineering — built to make mastery stick, not just notes to reread.

**🌐 Live site: https://ai-enginering-resource.netlify.app/**

**10 courses · 93 chapters · 367 official figures · 895 Recall Gym cards · 1,730 interview questions**

## What's inside

| Course | Chapters | Content |
|---|---|---|
| Python | 10 | Python for AI: NumPy, pandas, APIs, reproducibility |
| Stats | 10 | Probability, inference, regression, stats for ML |
| Machine Learning | 10 | Concepts, algorithms, evaluation (from handwritten notes) |
| Deep Learning | 10 | ANN foundations, backprop, CNNs, Transformers, deployment |
| NLP (LLM Course, Ch 0–12) | 13 | Transformers → fine-tuning → reasoning models |
| Audio Course (U0–8) | 9 | Audio data, pipelines, ASR, TTS, real-world apps |
| Computer Vision (Community CV Course, U0–13) | 14 | CNNs, ViTs, multimodal, generative, 3D, ethics |
| Agents Course (U0–4 + bonuses) | 8 | Tools/ReAct, smolagents/LangGraph/LlamaIndex, GAIA challenge |
| Post Training (a smol course) | 8 | Fine-tuning: SFT → DPO → VLMs → evaluation |
| Inference Engineering | 1 | LLM serving: prefill/decode, KV-cache, quantization, frameworks |

## The learning system

- **Notes** — precise, simple-English chapters: *What is → Key Points → How it Works (Mermaid) → Example → Advantages/Limitations → Key Parameters*, with official course images embedded at their original URLs.
- **Interview** — 150–200 deductive questions per course (why/how/compare/scenario/pitfall/calculate), grouped chapter-wise with one-click jumps back to the concept.
- **Resources** — official course links, GitHub repos, project briefs, and every chapter's source links.
- **🏋 Recall Gym** — evidence-based retrieval practice: free-recall cards with confidence-before-reveal, feedback, and spaced repetition (+1d → +3d → +7d → +21d), plus on-device Whisper speech-to-text answers.

## Run it locally

Open `index.html` (double-click, works offline) — or serve it:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

After editing any note, regenerate the frontend bundle:

```bash
python tools/build_notes_data.py
```

## Deploy (Netlify)

This repo root **is** the deployed site (`index.html` + `assets/notes-data.js` + `netlify.toml`), live at **https://ai-enginering-resource.netlify.app/**. In Netlify: **Publish directory:** `.` (repo root), **Build command:** *(empty)* — every push redeploys automatically.

## Learn any new topic

Built with a reusable course-generation workflow: say *"I want to learn X"* and it researches the official source, then creates a ≤10-chapter course in the same style — notes, diagrams, images, gym cards, interview deck, and frontend registration included.

> Every chapter follows one writing rule: simple English, definition-first, worked examples, Mermaid diagrams, and official images — precise enough to revise from in minutes, complete enough to learn from scratch.
