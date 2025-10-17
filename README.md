🤖 DeAI Market Analyst Network

A decentralized network of autonomous AI agents that analyze crypto markets in real-time using reasoning and natural language interaction.
🎯 Problem Statement
Traditional crypto analytics tools (CoinMarketCap, TradingView) only display raw data without intelligent interpretation. Users must manually analyze trends, correlations, and sentiment across multiple sources.
💡 Solution
DeAI Market Analyst Network is a multi-agent system that:

📊 Autonomously collects market data from multiple sources
🧠 Reasons about market conditions using MeTTa Knowledge Graphs
💬 Enables natural language queries through ASI:One Chat Protocol
🤝 Demonstrates true agent-to-agent collaboration on Agentverse

🏗️ Architecture
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│   User      │────────▶│  Chat Agent      │────────▶│  Reasoning  │
│  (ASI:One)  │         │  (ASI Protocol)  │         │   Agent     │
└─────────────┘         └──────────────────┘         └──────┬──────┘
                                                             │
                                                             ▼
                                                      ┌─────────────┐
                                                      │ MeTTa KB    │
                                                      └──────▲──────┘
                                                             │
                                                      ┌──────┴──────┐
                                                      │ Data Agent  │
                                                      │ (Collector) │
                                                      └─────────────┘
Agent Roles
1. 🕵️ Data Fetch Agent

Purpose: Collects real-time market data
Sources: CoinGecko API, sentiment feeds
Output: Price, volume, 24h changes
Address: agent1q... (see below)

2. 🧠 Reasoning Agent

Purpose: Analyzes and reasons about market conditions
Tech: MeTTa Knowledge Graphs
Capabilities:

Detects bullish/bearish trends
Identifies correlations
Stores relational market knowledge


Address: agent1q... (see below)

3. 💬 Chat Interface Agent

Purpose: Natural language interface for users
Tech: ASI:One Chat Protocol
Features:

Accepts plain English queries
Returns analyzed insights
Interactive Q&A


Address: agent1q... (see below)

🚀 Quick Start
Prerequisites

Python 3.8+
pip
Agentverse account

Installation

Clone the repository

bashgit clone https://github.com/YOUR_USERNAME/deai-market-analyst-network.git
cd deai-market-analyst-network

Create virtual environment

bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies

bashpip install -r requirements.txt

Configure environment

bashcp .env.example .env
# Edit .env with your configuration

Run agents locally

bash# Terminal 1: Data Agent
python agents/data_agent.py

# Terminal 2: Reasoning Agent
python agents/reasoning_agent.py

# Terminal 3: Chat Agent
python agents/chat_agent.py
🔗 Agent Addresses
Data Fetch Agent:

Address: agent1q...
Agentverse: View on Agentverse

Reasoning Agent:

Address: agent1q...
Agentverse: View on Agentverse

Chat Interface Agent:

Address: agent1q...
Agentverse: View on Agentverse
ASI:One: Chat Now

💬 Example Queries
Try asking the Chat Agent:

"What tokens are showing bullish momentum today?"
"Summarize market sentiment for top 5 coins"
"Which coins have unusual volume spikes?"
"Is there correlation between BTC and ETH today?"

🛠️ Technology Stack

Fetch.ai uAgents: Multi-agent framework
SingularityNET MeTTa: Knowledge graph reasoning
ASI:One Chat Protocol: Natural language interface
Agentverse: Agent registry and orchestration
CoinGecko API: Market data source

📊 MeTTa Knowledge Representation
Example of how market knowledge is stored:
metta(trending BTC bullish high-volume)
(correlation BTC ETH 0.85)
(sentiment-shift negative-to-positive DOGE)
(volume-spike SOL 2.3x)
🎥 Demo Video
▶️ Watch Demo Video
📝 Development Log

 Project setup and architecture design
 Data Fetch Agent implementation
 Reasoning Agent with MeTTa integration
 Chat Agent with ASI:One protocol
 Multi-agent communication testing
 Agentverse deployment
 Documentation and demo video

🏆 Hackathon Criteria Coverage
CriteriaImplementationStatusFunctionality3 working agents with real-time communication✅ASI Tech UsageuAgents + MeTTa + Chat Protocol + Agentverse✅InnovationFirst decentralized reasoning network for crypto✅Real-World ImpactSolves actual trader pain points✅UX & PresentationClean demo + comprehensive docs✅
🤝 Contributing
This is a hackathon project, but suggestions are welcome! Open an issue or PR.
📄 License
MIT License
👥 Team

Your Name - GitHub | Twitter

🙏 Acknowledgments

ASI Alliance & Fetch.ai Innovation Lab
SingularityNET for MeTTa
Hackathon organizers and mentors


Built with ❤️ for ASI Alliance Hackathon 2025
