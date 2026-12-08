# Behrad Tabrizipour · Applied AI Engineer

**Custom AI Agents · LLM Engineering · Conversational AI · Industrial Machine Learning**

I build custom AI agents and applications, from RAG chatbots and voice agents to agentic video generation workflows. At DrillAI, I work on language models that answer questions from engineering standards, tool-using agents for well planning, and predictive models that help engineers interpret drilling data.

I started in petroleum engineering and earned an M.Sc. with a thesis on applying deep learning to fractured-rock characterization. That background still shapes how I approach AI projects. I spend time understanding how the data was collected, evaluating where a model falls short, and making its outputs useful to the people who rely on them.

## Custom AI agents and LLM engineering

- **Agent architecture and tool calling.** I design custom agent loops, structured tool interfaces, and API integrations. I choose between a predefined workflow, a single tool-using agent, and multi-agent orchestration based on how much the task needs to adapt. I give tools clear schemas, validate inputs, and make errors actionable. [Anthropic’s guide to tool design](https://www.anthropic.com/research/writing-tools-for-agents)
- **Harness engineering and agent evaluation.** I design the runtime that orchestrates tool calls, tracks execution state, and records traces. I use checkpoints for longer tasks, plan for failures and retries, and add human approval where actions have consequences. I evaluate both tool use and the final task outcome with representative cases. [Long-running agent harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) · [Agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- **Context engineering and RAG.** I manage system instructions, conversation history, retrieved evidence, and tool outputs within a context budget. For longer sessions, I use selective retrieval and summaries to preserve the information needed for the next step. I’ve built a citation-based knowledge assistant over more than 100 technical and contract documents and fine-tuned an open LLM on drilling and well-integrity questions using LoRA. [Anthropic’s context engineering guide](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- **LLM selection.** I compare models on representative tasks using output quality, tool-call reliability, latency, context needs, and cost per completed task. I choose where a faster model is sufficient and where a stronger reasoning model is worth the trade-off. [Claude Academy’s Choosing the Right Model lesson](https://academy.claude.com/courses/claude-platform-101/choosing-the-right-model)
- **Local LLM deployment and inference.** I’ve deployed large language models locally and currently run inference services using vLLM. [vLLM](https://docs.vllm.ai/)
- **AI-assisted software development.** I use AI tools for research, prototyping, implementation, and test design. I give them explicit requirements and acceptance criteria, then review changes and verify results through tests or direct checks. [Anthropic’s AI Fluency Framework](https://www-cdn.anthropic.com/334975cdec18f744b4fa511dc8518bd8d119d29d.pdf)

## Conversational AI and multimodal applications

- **Chatbots and voice agents.** I build conversational applications from the ground up. My projects include support chatbots with source-backed answers, persistent transcripts and human handoff, as well as a voice receptionist with call handling, consent capture and booking workflows.
- **Agentic video generation.** I’ve helped build video-generation applications from scratch, combining agent-driven workflows with generative video tools and an application interface.
- **Language model development from scratch.** I can implement and train GPT-style language models, including tokenization, training-data preparation, decoder-only Transformer architecture, training and evaluation, and text generation. I’m currently building a GPT-style implementation as a hands-on example.

## Industrial AI and computer vision

- **Industrial machine learning.** I’ve developed models for predicting drilling rate, selecting drill bits, and identifying intervals with elevated stuck-pipe risk. My work spans feature engineering from sensor streams, comparing recurrent and tree-based models, and integrating predictions into tools for engineers.
- **Computer vision and document intelligence.** I’ve worked with OCR and vision-language models to extract structured fields from identity and insurance documents. In my research, I benchmarked U-Net against watershed and multi-Otsu methods for segmenting fractures in micro-CT images.
- **Data pipelines and applications.** I’ve turned daily drilling reports into structured datasets and Power BI dashboards. I also build Python APIs and browser interfaces for workflows where people need to inspect, edit, and approve AI outputs.

## Selected public projects

- **Clearwork** applies explicit cleaning rules to spreadsheet data and records what changed in an audit report. [Code](https://github.com/behradtbr/clearwork-data-cleaner) · [Demo](https://behradtbr.github.io/clearwork-data-cleaner/)
- **SaaS Support Chat Agent** answers from a reviewed knowledge base, shows its sources, and hands conversations to staff with the transcript intact. [Code](https://github.com/behradtbr/saas-support-chat-agent) · [Demo](https://behradtbr.github.io/saas-support-chat-agent/)
- **Reception** is a Twilio voice receptionist that captures booking requests, sends booking links with caller consent, and updates booking status from Calendly callbacks. [Code](https://github.com/behradtbr/ai-phone-receptionist) · [Demo](https://behradtbr.github.io/ai-phone-receptionist/)
- **ERP Entry Desk** turns supported text inputs into validated, editable records and lets users review them before saving to a sandbox. [Code](https://github.com/behradtbr/erp-entry-assistant) · [Demo](https://behradtbr.github.io/erp-entry-assistant/)
- **Fieldnotes Writing Studio** generates editable Persian and English drafts from supplied references using local Qwen inference. The public demo includes three long-form articles on AI. [Code](https://github.com/behradtbr/ai-education-writing-studio) · [Demo](https://behradtbr.github.io/ai-education-writing-studio/)
- **Multiphase Image Segmentation** contains the research code for comparing deep learning and conventional methods on fractured-media micro-CT images. [Code](https://github.com/behradtbr/Image-Segmentation_Interpore)

## Tools I use

- **Modeling and evaluation** : Python, PyTorch, scikit-learn, pandas, NumPy, OpenCV
- **LLM engineering** : vLLM, Hugging Face Transformers, LoRA and PEFT, LangChain, LangGraph, FAISS
- **Applications and data** : FastAPI, SQL, Docker, React, Power BI

## Research, teaching, and recognition

- I co-authored an **SPE ADIPEC 2025** paper on real-time drill-bit selection. The study compared an MLP and a Random Forest using more than one million drilling records. [SPE paper](https://onepetro.org/SPEADIP/proceedings-abstract/25ADIP/25ADIP/D021S081R009/793051)
- I co-authored an **InterPore Journal** paper on benchmarking deep learning and conventional methods for multiphase segmentation of naturally fractured media. [InterPore research highlight](https://interpore.org/node/1327)
- I taught applied data science for the oil industry at **Maktabkhooneh**, covering Python, statistics, and machine learning, and mentored student projects.
- A personalized trading assistant I developed using NLP and machine learning earned **first place in the Third National Rahisho Competition** in 2026.

[LinkedIn](https://www.linkedin.com/in/behrad-tabrizipour-9ba7b6229) · [Kaggle](https://www.kaggle.com/behradtabrizipour) · [Google Scholar](https://scholar.google.com/citations?user=6P0Oh3gAAAAJ&hl=en)
