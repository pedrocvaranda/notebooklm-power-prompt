# 🧠 NotebookLM Power Prompt

**Gerador de prompts de alta performance para maximizar o aprendizado no NotebookLM**

---

## 🎯 O que é isso?

Este projeto responde uma pergunta prática: **"Como extrair o máximo de qualquer fonte no NotebookLM com um prompt estruturado e personalizado?"**

**Funcionalidades principais:**

* ⚙️ **4 dimensões configuráveis** — Objetivo, Saída, Nível e Estratégia pedagógica
* 🤖 **Geração automática de prompt** — estrutura otimizada com base nos parâmetros selecionados
* ✅ **Estratégias pedagógicas combinadas** — conexões prévias, lacunas de conhecimento, analogias e contra-argumentos
* 📋 **Cópia com 1 clique** — prompt pronto para colar diretamente no NotebookLM
* 🔁 **Verificação de retenção embutida** — toda saída inclui 3 perguntas de nível crescente

---

## 🚀 Como usar

### Acesso direto

Abra o arquivo `index.html` no navegador — nenhuma instalação necessária.

```bash
# Clone o repositório
git clone https://github.com/pedrocvaranda/notebooklm-power-prompt.git
cd notebooklm-power-prompt

# Abra no navegador
open index.html
```

### Seu primeiro prompt

1. **Selecione seu objetivo** — Compreensão profunda, Aplicação prática, Revisão/síntese ou Pesquisa acadêmica
2. **Escolha a saída** — Perguntas socráticas, Mapa conceitual, Flashcards (Anki) ou Resumo executivo
3. **Defina o nível** — Iniciante, Intermediário, Avançado ou Especialista
4. **Ative estratégias pedagógicas** — seleção múltipla disponível
5. Clique em **→ Gerar prompt personalizado**
6. Copie e cole no chat do NotebookLM

---

## 📐 Modelo

### As 4 Dimensões de Configuração

| # | Dimensão | Opções |
|---|----------|--------|
| 1 | Objetivo de aprendizado | Compreensão profunda, Aplicação prática, Revisão/síntese, Pesquisa acadêmica |
| 2 | Saída principal | Perguntas socráticas, Mapa conceitual, Flashcards (Anki), Resumo executivo |
| 3 | Nível de profundidade | Iniciante, Intermediário, Avançado, Especialista |
| 4 | Estratégia pedagógica | Conexões prévias, Lacunas de conhecimento, Analogias, Contra-argumentos |

### Critério de qualidade do prompt

Um prompt é considerado **completo** quando inclui: varredura analítica da fonte, formato de saída estruturado, estratégias pedagógicas ativas e seção de Verificação de Retenção ao final.

### As 3 seções obrigatórias do prompt gerado

```
Parâmetros (azul)      →  objetivo, nível, formato de saída e estratégias ativas
Instruções de execução →  5 diretrizes sequenciais de análise e produção de conteúdo
Verificação de retenção→  3 perguntas crescentes: factual → analítica → transferência
```

---

## 📂 Estrutura do Projeto

```
notebooklm-power-prompt/
├── README.md
├── index.html          # Interface principal (standalone, sem dependências)
└── assets/             # Imagens e recursos visuais
```

---

## 🧪 Exemplos de uso no NotebookLM

### Exemplo 1: Estudo de artigo científico

Configuração sugerida:
- Objetivo → Pesquisa acadêmica
- Saída → Perguntas socráticas
- Nível → Avançado
- Estratégias → Lacunas de conhecimento + Contra-argumentos

### Exemplo 2: Revisão antes de prova

Configuração sugerida:
- Objetivo → Revisão / síntese
- Saída → Flashcards (Anki)
- Nível → Intermediário
- Estratégias → Conexões prévias + Analogias

### Exemplo 3: Aprendizado de novo tema

Configuração sugerida:
- Objetivo → Compreensão profunda
- Saída → Mapa conceitual
- Nível → Iniciante
- Estratégias → Conexões prévias + Analogias

### Exemplo 4: Exportar para Obsidian/Notion

Após receber a resposta do NotebookLM, use o follow-up:

```
"Formate tudo como Markdown para eu colar no Obsidian/Notion."
```

---

## ⚠️ Observações importantes

* **Resultados dependem da qualidade da fonte** — fontes bem estruturadas produzem respostas melhores
* **Evite perguntas genéricas** — o NotebookLM tem acesso direto ao conteúdo; seja específico
* **Itere com follow-ups** — o prompt inicial é um ponto de partida, não o fim
* **Ajuste o nível** — cada fonte e cada aprendiz têm dinâmicas próprias

---

## 👨‍🔬 Sobre o autor

**Pedro Coutinho Varanda**

* 🥇 **#1 Brasil** — Olimpíada Nacional de Astronomia (OBA 2025, Nota Máxima)
* 🥈 **#2 Brasil** — OBA 2023
* 🥉 **#3 Brasil** — OBA 2024
* 🎯 **3× Selecionado** — International Olympiad on Astronomy and Astrophysics (IOAA)
* 🥇 **4× Ouro** — Competição Canguru de Matemática (2022–2025)

Entusiasta de ML/AI | Rio de Janeiro, Brasil 🇧🇷

[GitHub](https://github.com/pedrocvaranda) • [Email](mailto:pedrocvaranda@gmail.com)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir um Pull Request.

1. Faça um fork do repositório
2. Crie sua branch (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas alterações (`git commit -m 'Add NovaFuncionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

---

## 📝 Licença

Este projeto está licenciado sob a MIT License — veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🔗 Projetos relacionados

* [Modelo de Alocação de Caixa](https://github.com/pedrocvaranda/modelo_alocacao_caixa) — Sistema de alocação de capital com simulação de cenários e otimização por ML
* [Varandian Optics Simulator](https://github.com/pedrocvaranda/varadian-optics-simulator) — Simulador de propagação de luz em espaços curvos
* [Chess Trainer](https://github.com/pedrocvaranda/treinador-xadrez) — Treinador de aberturas de xadrez com IA

---

![HTML](https://img.shields.io/badge/HTML-5-orange.svg)
![CSS](https://img.shields.io/badge/CSS-3-blue.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
