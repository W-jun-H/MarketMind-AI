# MarketMind-AI
This repo is solely used for recording the project reproducing and modifications making. Not for any publication or commercial use.

MarketMind AI is a multi-agent market research and simulated trading decision framework. It coordinates large language-model agents that analyze market data, company fundamentals, news, and social sentiment, debate investment interpretations, assess risk, and produce a final portfolio decision.

The project is intended for research and educational use. It does not place orders with a broker and its output is not financial, investment, or trading advice.

## What You Can Do

- Analyze equities and other Yahoo Finance-supported instruments, including exchange-qualified international tickers and supported crypto tickers.
- Choose from multiple hosted LLM providers or connect a local model server.
- Inspect agent activity and the final decision in an interactive terminal UI.
- Save a report containing the individual analysis, research, trading, risk, and portfolio sections.
- Optionally resume interrupted runs with LangGraph checkpoints.

## Framework

MarketMind AI is implemented in Python and uses **LangGraph** to coordinate agents and share analysis state. The agent clients and model integrations use the LangChain ecosystem. Data collection and indicator calculation use project-specific data-flow adapters, Yahoo Finance, `pandas`, and `stockstats`. The terminal interface is built with Typer and Rich.

The analysis flow is organized into these roles:

1. **Analyst team** — market/technical, fundamental, news, and sentiment analysts gather and interpret evidence.
2. **Research team** — bullish and bearish researchers debate the evidence; the research manager consolidates their findings.
3. **Trader** — turns the research into a proposed trading plan.
4. **Risk team** — aggressive, neutral, and conservative analysts assess the proposal and its risks.
5. **Portfolio manager** — produces the final simulated portfolio decision.

The exact analyst selection and research depth can be adjusted in the interactive CLI.

## Requirements

- Python **3.10 or later** (Python 3.12 is a good starting choice).
- `pip` and an internet connection to install packages, call the selected LLM provider, and retrieve market/news data.
- An API key for the LLM provider you select.
- A terminal that supports interactive input. On Windows, use Windows Terminal, PowerShell, or Command Prompt; avoid piped or embedded terminals that do not provide a real console.

## Installation

Clone or download this repository, then open a terminal in its root directory (the directory containing `pyproject.toml`).

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

If PowerShell prevents environment activation, either use the Python executable directly at `.venv\Scripts\python.exe` or activate the environment using a terminal permitted by your local policy.

### macOS / Linux

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

The project's runtime dependencies are declared in `pyproject.toml` and are installed by `pip install -e .`. For running the test suite or linting, install the development extras:

```bash
python -m pip install -e ".[dev]"
pytest
```

## Required APIs

### LLM provider

Every analysis needs a working LLM provider. The default configuration uses OpenAI, so configure `OPENAI_API_KEY` before starting unless you choose another provider in the CLI or through configuration.

Create a `.env` file in the project directory or set environment variables in your shell. The project loads `.env` files automatically. Keep keys private and do not commit them.

```dotenv
OPENAI_API_KEY=your-key
```

The supported providers and their commonly used environment variables include:

| Provider | Environment variable / configuration |
| --- | --- |
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Google Gemini | `GOOGLE_API_KEY` |
| Azure OpenAI | `AZURE_OPENAI_API_KEY` and the Azure endpoint/deployment settings |
| xAI | `XAI_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| Qwen | `DASHSCOPE_API_KEY` (international) or `DASHSCOPE_CN_API_KEY` (China) |
| GLM | `ZHIPU_API_KEY` (international) or `ZHIPU_CN_API_KEY` (China) |
| MiniMax | `MINIMAX_API_KEY` (global) or `MINIMAX_CN_API_KEY` (China) |
| OpenRouter | `OPENROUTER_API_KEY` |
| Mistral | `MISTRAL_API_KEY` |
| Kimi / Moonshot | `MOONSHOT_API_KEY` |
| Groq | `GROQ_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY` |
| OpenAI-compatible endpoint | `OPENAI_COMPATIBLE_API_KEY` if required, plus the endpoint URL |
| Amazon Bedrock | AWS credentials and `AWS_DEFAULT_REGION` |
| Ollama | No key for a local server; configure `OLLAMA_BASE_URL` for a non-default URL |

Use the model IDs supported by your provider and account. Provider availability, model names, and API pricing can change; confirm them with the provider before running a long analysis.

### Market and supplementary data

- **Yahoo Finance** is the default source for core price, technical, and news data and does not require an API key in this project. Availability and rate limits are controlled by the upstream service.
- The default macro-data vendor is **FRED**. A free `FRED_API_KEY` is needed for macroeconomic time series; without it, FRED data is unavailable to the analysis. Obtain a key from the [FRED API](https://fred.stlouisfed.org/docs/api/api_key.html).
- **Alpha Vantage** is optional. Configure `ALPHA_VANTAGE_API_KEY` if you select Alpha Vantage as a data vendor.
- Polymarket prediction-market data is supported without an API key.
- Sentiment, filing, and other supplementary data availability depends on the upstream service and the selected analysis tools.

The default provider and other settings can be overridden with environment variables. For example:

```dotenv
TRADINGAGENTS_LLM_PROVIDER=openai
TRADINGAGENTS_DEEP_THINK_LLM=your-provider-model
TRADINGAGENTS_QUICK_THINK_LLM=your-provider-model
TRADINGAGENTS_OUTPUT_LANGUAGE=English
TRADINGAGENTS_TEMPERATURE=0
```

For local Ollama models, install and start Ollama separately, pull a model with `ollama pull <model-name>`, and select the `ollama` provider. For a compatible server such as vLLM or LM Studio, select `openai_compatible` and configure its base URL. If you use Amazon Bedrock, install its optional integration:

```bash
python -m pip install -e ".[bedrock]"
```

## CLI Usage

If the command is not available in your terminal, activate the virtual environment or run the source entry point:

```bash
python -m cli.main
```

The CLI guides you through selecting a ticker, analysis date, provider/model, analysts, and research depth. It streams progress in the terminal and asks whether to save and display the completed report. By default, a saved report is placed under `reports/<TICKER>_<timestamp>/`.

The command-line app is interactive; `analyze` is its subcommand:

```bash
tradingagents analyze
tradingagents analyze --checkpoint
tradingagents analyze --no-checkpoint
tradingagents analyze --clear-checkpoints
```

- `--checkpoint` saves progress after each graph node so an interrupted run can resume. `--no-checkpoint` disables it for that run.
- `--clear-checkpoints` clears saved checkpoints before starting.
- To see the installed command's help, run `tradingagents --help` or `tradingagents analyze --help`.

Ticker examples include `AAPL`, `NVDA`, `0700.HK`, `7203.T`, `600519.SS`, `RELIANCE.NS`, and `BTC-USD`. Use the symbol format accepted by the upstream market-data source.

## Python API

The graph can also be called directly from Python:

```python
from tradingagents.default_config import DEFAULT_CONFIG
from tradingagents.graph.trading_graph import TradingAgentsGraph

config = DEFAULT_CONFIG.copy()
config["llm_provider"] = "openai"
config["deep_think_llm"] = "your-provider-model"
config["quick_think_llm"] = "your-provider-model"

agents = TradingAgentsGraph(debug=True, config=config)
state, decision = agents.propagate("NVDA", "2026-10-18")
print(decision)
```

The example date is illustrative. Choose an analysis date appropriate to the data you want to examine and ensure the required credentials are set first. See `tradingagents/default_config.py` for configuration options.

## Reproducing Reports and Presentation Results

Sample outputs are included in [`Reports_Demo/`](Reports_Demo/). Each run can save a complete report and separate agent reports for analysts, research, trading, risk, and portfolio decision-making.

To reproduce an analysis as closely as possible:

1. Use the same source-code revision and Python dependency environment.
2. In the CLI, select the same ticker and analysis date as the report.
3. Select the same LLM provider, model IDs, analyst set, and research depth.
4. Configure the same data vendors and relevant API keys. For historical comparisons, note that some sources (especially news and social sentiment) may return different data over time.
5. Save the generated report beside the corresponding sample, and compare the individual agent reports as well as the final decision.

LLM responses and live data are not guaranteed to be deterministic. Even when the ticker, date, and configuration are fixed, provider-side model updates, sampling, and changing news/social data can produce different wording or decisions. A historical analysis date does not freeze all live data sources. Record the run date, source-code revision, model/provider, and configuration alongside any result used in a report or presentation.

The project stores its default decision memory under `~/.tradingagents/memory/trading_memory.md` and cached data/checkpoints under `~/.tradingagents/cache/`. These files can affect later runs. To use a clean cache or memory for a comparison, configure separate paths with `TRADINGAGENTS_CACHE_DIR` and `TRADINGAGENTS_MEMORY_LOG_PATH`.

## License and Disclaimer

See [`LICENSE`](LICENSE) for license terms. MarketMind AI is a research framework, not financial advice or a guarantee of investment performance. Always independently verify data, assumptions, and conclusions.

### Acknowledgement
This repo is based on [TradingAgent](https://github.com/TauricResearch/TradingAgents).
