# NotebookLM Power Prompt

**High-performance prompt generator to maximize learning in NotebookLM**

---

## What is This?

This project answers a practical question: **"How do you extract the maximum value from any source in NotebookLM using a structured, personalized prompt?"**

[**TEST NOW!**](https://pedrocvaranda.github.io/notebooklm-power-prompt/)

**Key features:**

* **4 configurable dimensions** — Objective, Output, Level, and Pedagogical Strategy
* **Automatic prompt generation** — optimized structure based on selected parameters
* **Combined pedagogical strategies** — prior connections, knowledge gaps, analogies, and counter-arguments
* **1-click copy** — prompt ready to paste directly into NotebookLM
* **Built-in retention check** — every output includes 3 questions of increasing difficulty
* **EN / PT-BR toggle** — full interface and generated prompt in both languages

---

## How to Use

### Direct access

Open `index.html` in your browser — no installation required.

```bash
# Clone the repository
git clone https://github.com/pedrocvaranda/notebooklm-power-prompt.git
cd notebooklm-power-prompt

# Open in browser
open index.html
```

### Your first prompt

1. **Select your objective** — Deep understanding, Practical application, Review/synthesis, or Academic research
2. **Choose the output** — Socratic questions, Concept map, Flashcards (Anki), or Executive summary
3. **Set the level** — Beginner, Intermediate, Advanced, or Expert
4. **Activate pedagogical strategies** — multi-select available
5. Click **→ Generate personalized prompt**
6. Copy and paste into the NotebookLM chat

---

## Model

### The 4 Configuration Dimensions

| # | Dimension | Options |
|---|-----------|---------|
| 1 | Learning objective | Deep understanding, Practical application, Review/synthesis, Academic research |
| 2 | Primary output | Socratic questions, Concept map, Flashcards (Anki), Executive summary |
| 3 | Depth level | Beginner, Intermediate, Advanced, Expert |
| 4 | Pedagogical strategy | Prior connections, Knowledge gaps, Analogies, Counter-arguments |

### Prompt quality criterion

A prompt is considered **complete** when it includes: analytical scan of the source, structured output format, active pedagogical strategies, and a Retention Check section at the end.

### The 3 mandatory sections of the generated prompt

```
Parameters           →  objective, level, output format, and active strategies
Execution instructions → 5 sequential directives for analysis and content production
Retention check      →  3 escalating questions: factual → analytical → transfer
```

---

## Project Structure

```
notebooklm-power-prompt/
├── README.md
└── index.html     # Standalone interface (no external dependencies)
```

---

## Usage Examples

### Example 1: Studying a scientific paper

Suggested configuration:
- Objective → Academic research
- Output → Socratic questions
- Level → Advanced
- Strategies → Knowledge gaps + Counter-arguments

### Example 2: Reviewing before an exam

Suggested configuration:
- Objective → Review / synthesis
- Output → Flashcards (Anki)
- Level → Intermediate
- Strategies → Prior connections + Analogies

### Example 3: Learning a new topic from scratch

Suggested configuration:
- Objective → Deep understanding
- Output → Concept map
- Level → Beginner
- Strategies → Prior connections + Analogies

### Example 4: Exporting to Obsidian/Notion

After receiving NotebookLM's response, use the follow-up:

```
"Format everything as Markdown so I can paste it into Obsidian/Notion."
```

---

## Important Notes

* **Results depend on source quality** — well-structured sources produce better responses
* **Avoid generic questions** — NotebookLM has direct access to the content; be specific
* **Iterate with follow-ups** — the initial prompt is a starting point, not an endpoint
* **Adjust the level** — every source and every learner has their own dynamics

---

## About the Author

**Pedro Coutinho Varanda** — Incoming B.Sc. student in Applied Mathematics at **FGV EMAp** (2nd place admission, full scholarship, starting 2027), working at the intersection of quantitative finance, machine learning, and Monte Carlo simulation. Author of *Varandian Optics: A Non-Euclidean Formulation of Light Propagation*.

### Olympiad Highlights
- **IYMC 2026:** Silver Medal — **#2 in Brazil** (Top 2% Global)
- **IOAA:** 4× Selected for the Brazilian National Team Selection
- **OBA 2025:** Gold Medal — **#1 in Brazil** (Perfect Score) *(also #2 in Brazil in 2023 and #3 in 2024)*
- **Kangaroo Math (Canguru):** 4× Consecutive Gold Medals (2022–2025) + Silver Medal (2026)

📍 Rio de Janeiro, Brazil

[GitHub](https://github.com/pedrocvaranda) • [ORCID](https://orcid.org/0009-0004-5199-1745) • [Email](mailto:pedrocvaranda@gmail.com)
 
---

## Contributing

Contributions are welcome! Feel free to open a Pull Request.

1. Fork the repository
2. Create your branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Related Projects

* [Cash Allocation Model](https://github.com/pedrocvaranda/modelo_alocacao_caixa) — Capital allocation system with scenario simulation and ML optimization
* [Varandian Optics Simulator](https://github.com/pedrocvaranda/varadian-optics-simulator) — Light propagation simulator in curved spaces
* [Chess Trainer](https://github.com/pedrocvaranda/treinador-xadrez) — AI-powered chess opening trainer

---

![HTML](https://img.shields.io/badge/HTML-5-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
