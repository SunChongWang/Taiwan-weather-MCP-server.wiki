# Taiwan-weather-MCP-server
The server retrieves and transforms the raw weather data from the CWA to the agent calling the tools. 
## Installation
<pre>
Config = {
        "cwa": {
                 "command": "python",
                 "args": ["your_local_file_directory/server.py","--ui_mode","terminal"],
                 "transport": "stdio",
                 "env": {
                    "CWA_API_KEY": "your_cwa_api_key"
                 }
        }
}</pre>
where "your_local_file_directory" is the directory containing the downloaded source files, and "your_cwa_api_key" is the api key which can be obtained for free with a CWA account (https://opendata.cwa.gov.tw/userLogin). 
## Usage
<pre>
import asyncio
from langchain_community.chat_models import ChatOllama
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import AgentType, initialize_agent

llm = ChatOllama(model="qwen3:14b") # or other LLMs

# load the MCP tools
client = MultiServerMCPClient(Config) 
tools = asyncio.run(client.get_tools())

# create an react agent that have access to the MCP tools
agent = initialize_agent(
    tools, llm, agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION, verbose=True
)

# user query
query = "what's the current weather in Taipei?"
response = asyncio.run(agent.ainvoke(query))
</pre>
