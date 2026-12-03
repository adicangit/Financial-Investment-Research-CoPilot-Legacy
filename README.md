# Financial Investment Research CoPilot (Legacy)

I built this during my apprenticeship under Jigar Gupta at Fidura AI. It laid the foundation for my work in AI engineering. I already knew machine learning, deep learning and a fair bit about LLMs, but this is where I first learned to actually put them to work and watch the magic happen. It was my launch pad, and it has helped me stay ahead of the curve on AI ever since.

It's a Streamlit chat app where you ask questions about stocks. A LlamaIndex ReAct agent answers them, using Yahoo Finance for market data and Tavily for web search. The model is Llama 3.3 70B running on Groq, which back then gave you a free daily token allowance.

I'm keeping it here as it was, as a vintage piece. LlamaIndex has changed a lot since then, so `requirements.txt` pins the versions from May 2025, when this was written.

## Running it

It needs Python 3.11.

```
pip install -r requirements.txt
streamlit run app.py
```

Put your Tavily key in a `.env` file as `TAVILY_API_KEY=...`, and paste your Groq key into the sidebar once the app opens.
