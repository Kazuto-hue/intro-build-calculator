<h1 align="center">Intelligent Calculator</h1>

<p align="center">
  <strong>A LangChain agent that solves word problems by choosing the right tool, and asks for missing values instead of guessing.</strong>
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/Kazuto-hue/intro-build-calculator/blob/main/Intilligent_calculator.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
  <img src="https://img.shields.io/badge/LangSmith-tracing-1a1a1a?style=flat-square" alt="LangSmith" />
</p>

---

## What it does

LLMs are good at reading a problem but can be shaky at arithmetic. This agent splits the work: the model understands the question, and **tools** do the maths.

| Ask | What the agent does |
|-----|---------------------|
| *"One person brings five apples and another brings ten. How many apples are there?"* | Calls `add(5, 10)` and answers **15 apples** |
| *"The top of a tree is 10 m above my eye level and the angle of elevation is 30°. How far away is the tree?"* | Calls `tree_distance(10, 30)` and answers **17.32 m** |
| *Same tree question, no angle given* | Calls nothing and **asks you for the angle** |

## How it works

- **Model:** `openai/gpt-oss-20b` on Groq, at temperature 0
- **Tools:** two `@tool` functions, `add` and `tree_distance` (trigonometry: `height / tan(angle)`), with input checks
- **Agent:** built with LangChain's `create_agent`. Its system prompt tells it to call one matching tool, never guess inputs, and always give units.
- **Observability:** optional LangSmith tracing, so you can inspect every tool call

## Run it

1. Click **Open in Colab** above.
2. Run the cells in order. You'll be asked for a free [Groq API key](https://console.groq.com/keys).
3. The LangSmith tracing cells are optional.

## Files

- `Intilligent_calculator.ipynb`: the full notebook

---

<p align="center">
  Built by <a href="https://raju-giri.vercel.app">Raju Giri</a>
</p>
