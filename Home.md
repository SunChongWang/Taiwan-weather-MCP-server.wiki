# Taiwan-weather-MCP-server
The server retrieves and transforms the raw weather data from the CWA to the agent calling the tools. 
## Installation
<pre>
Config = {
        "cwa": {
                 "command": "python",
                 "args": ["your local file directory/server.py","--ui_mode","terminal"],
                 "transport": "stdio",
                 "env": {
                    "CWA_API_KEY": "your cwa api key"
                 }
        }
}</pre>
where "your local file directory" contains the source files, and "your cwa api key" is the api key which can be applied from the CWA website for free. 
## Usage
import asyncio
from langchain_community.chat_models import ChatOllama
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import AgentType, initialize_agent

llm = ChatOllama(model="gemma3:27b-it-qat")

client = MultiServerMCPClient(myConfig)

tools = asyncio.run(client.get_tools())

agent = initialize_agent(
    tools, llm, agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION, verbose=True
)

response = asyncio.run(agent.ainvoke("tell me the current weather in Taipei?"))

