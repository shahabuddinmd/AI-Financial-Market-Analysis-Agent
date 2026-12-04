# 📈 AI Financial Market Analysis Agent (n8n + Gemini Vision + TradingView)

An autonomous, conversational AI financial analyst built with **n8n**, **Google Gemini 2.5 Flash (Multimodal Vision)**, **Chart-IMG (TradingView API)**, and **Telegram**. 

Users can message any stock ticker (e.g., `AAPL`, `MSFT`, `NVDA`) via Telegram, and the AI agent dynamically generates a live TradingView candlestick chart with **Volume** and **MACD** indicators, visually analyzes the chart using computer vision, sends the chart image back to the user, and delivers a structured, executive-level investment summary.

---

## 🚀 Key Features

* **Conversational Telegram Interface:** Trigger on-demand technical analysis simply by typing a stock symbol or asking a market question in Telegram.
* **Live TradingView Chart Generation:** Integrates with the Chart-IMG API to fetch high-resolution, dark-mode `1W` NASDAQ candlestick charts overlaid with **Volume** and **MACD** indicators.
* **Multimodal AI Chart Vision:** Uses **Gemini 2.5 Flash** image analysis to inspect candlestick patterns (e.g., doji, hammer, engulfing), MACD crossovers, momentum histograms, support/resistance zones, and institutional volume spikes.
* **Modular Tool-Calling Architecture:** Implements an n8n LangChain AI Agent with window buffer memory and a dedicated sub-workflow tool (`Get Chart`) for clean separation of concerns.
* **Concise Executive Output:** Synthesizes deep technical data into a strict, easy-to-read summary covering *Candlestick Position*, *Market Review*, *Investment Outlook*, and *Suggested Risk Allocation*.

---

## 🛠️ Tech Stack & Integrations

* **Workflow Orchestration:** n8n (AI Agent, Sub-Workflow Tooling, HTTP Request)
* **LLM & Vision Model:** Google Gemini (`gemini-2.5-flash` & Gemini Chat Model)
* **Charting API:** Chart-IMG TradingView Advanced Chart API
* **Messaging & Delivery:** Telegram Bot API (`Telegram Trigger`, `sendPhoto`, `sendMessage`)

---

## ⚙️ Architecture & How It Works

1. **User Query:** A user sends a ticker symbol (e.g., *"Analyze AAPL"*) to the Telegram bot.
2. **Agent Routing:** The **n8n AI Agent** (equipped with conversational memory) recognizes the intent and invokes the `Get Chart` sub-workflow tool.
3. **Chart Rendering:** The sub-workflow calls the TradingView Chart-IMG API to generate a weekly chart with Volume and MACD studies.
4. **Visual Technical Analysis:** Gemini Vision analyzes the chart image across 6 technical dimensions (Candlesticks, MACD, Volume, Support/Resistance, Actionable Strategy, and Market Sentiment).
5. **Dual Delivery:** 
   * The rendered TradingView chart image is sent directly to the user's Telegram chat.
   * The AI Agent distills the detailed technical findings into a concise, scannable plain-text report and replies to the user.

---

## 📦 Setup & Installation

1. **Import Workflow:** Download `workflow.json` from this repository and import it into your n8n instance.
2. **Configure Credentials:**
   * **Telegram Bot API:** Add your bot token from `@BotFather` to the Telegram Trigger and Send nodes.
   * **Google Gemini API:** Connect your Google AI Studio API key to the Gemini Chat and Image Analysis nodes.
   * **Chart-IMG API:** Replace `YOUR_CHART_IMG_API_KEY` in the `Get Chart URL` HTTP node headers with your API key from [chart-img.com](https://chart-img.com).
3. **Link Sub-Workflow:** Ensure the `Get Chart` tool node points to your active chart-fetching sub-workflow ID.
4. **Activate:** Turn on the workflow and send a stock ticker to your Telegram bot!

---

## ⚠️ Disclaimer
*This project is built for educational, research, and automation demonstration purposes only. The AI-generated market insights do not constitute licensed financial or investment advice.*

---

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)
