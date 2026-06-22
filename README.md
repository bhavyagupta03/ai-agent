# ai-agent
# AI Web Search Agent

An autonomous AI agent that searches the web in real time 
to answer questions about current events and recent developments.

## How it works
- Uses Groq API with Qwen3 32B model
- Agent decides when to search based on the question
- Tavily API executes the actual web search
- Agent synthesizes search results into a final answer
- Runs an autonomous loop until it has enough information

## Stack
Python, Groq API, Tavily Search API
