# Foundations of Modern Algorithmic Trading

**Alejandro Reynoso · Second edition, December 2026**

A three-volume teaching and research collection with 25 companion Google Colab notebooks. The curriculum moves from transparent, time-aware experiments to machine learning and finally to portfolio decisions, execution, and governed AI trading systems.

**[Listen to the audio class](https://drive.google.com/file/d/1D5OtVm5-law4kBKAE6SuWmG3YVoZOqrk/view?usp=sharing)**

## The collection

The three second-edition volumes are in the [book folder](book/). Together they develop a research workflow from the construction of reliable market data to the design of an auditable AI trading platform. Each chapter has a corresponding notebook for experimentation.

### [Volume I — Foundations & Backtesting Core](book/foundations-volume-1-second-edition.pdf)

**Chapters 1–10 · From market observations to credible experiments**

Volume I establishes the mechanics behind systematic trading. It examines how prices and market data are formed, how timestamps, calendars and corporate actions affect interpretation, and why an observed price may differ from a tradable one. A transparent Python toolbox builds calculations from first principles, including returns, variance, covariance, drawdowns and portfolio exposures.

The volume then develops time-series analysis, causal feature engineering and backtesting. It asks what information was available at each decision, how orders and costs enter a simulation, and how to detect leakage or overly generous assumptions. Trend following, mean reversion and pairs, cross-sectional factors, and volatility targeting serve as controlled experiments in strategy design and risk measurement.

The companion notebooks emphasize readable calculations and synthetic data, where timing and signal structure can be controlled. Readers can use these experiments to understand failure modes before testing against real market data.

### [Volume II — Machine Learning for Trading](book/foundations-volume-2-second-edition.pdf)

**Chapters 11–15 · From predictive hypotheses to time-aware evaluation**

Volume II introduces machine learning within the research discipline established in Volume I. It covers target and horizon design, feature selection, baseline forecasts, loss functions and the translation of predictions into positions. Walk-forward evaluation preserves chronology and helps reveal whether a model generalizes to unseen periods.

Regularization, hyperparameter selection and neural networks are examined through the risks of overfitting and unstable relationships. Hidden Markov models provide a way to study changing market regimes, while event-driven and news or sentiment approaches explore information arriving at identifiable times.

The notebooks support comparisons between models and simple baselines, with attention to leakage, capacity, diagnostics and performance after trading frictions. The central question is whether predictive information remains useful out of sample across changing conditions.

### [Volume III — Portfolio, Execution & Deployment](book/foundations-volume-3-second-edition.pdf)

**Chapters 16–25 · From signals to an accountable trading system**

Volume III turns forecasts into portfolio and operational decisions. It develops portfolio construction under constraints, position sizing, leverage and risk budgets, then examines transaction costs, slippage and market microstructure. Reinforcement learning introduces sequential decisions under costs, and multi-strategy systems show how allocations across strategies and horizons interact.

The later chapters address model risk, explainability and robustness through stress tests and documented evidence. Data governance and regulatory context, infrastructure, implementation pathways and monitoring connect research prototypes to operational controls. AI-native assistants and agentic architectures are considered alongside auditability and human oversight.

The capstone brings these elements together in a full AI trading system, with explicit interfaces, manifests and evaluation criteria. The notebooks provide a laboratory for examining how allocation, execution, risk controls and governance affect the behavior of the complete system.

## How to use the notebooks

Read the corresponding chapter and open its notebook in Colab. Run cells in order, inspect the assumptions and diagnostics, and compare results against simple baselines. The collection emphasizes synthetic experiments, explicit decision-time information, reproducibility, realistic frictions, and independent validation. For machine learning, preserve chronology and evaluate out of sample. For deployment, document limits, monitoring, and human approval.

## Chapter and notebook index

### Volume I

| Chapter | Notebook |
| --- | --- |
| 1. Markets, Data, and the Logic of Algorithmic Trading | [GitHub](notebooks/chapter_1.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_1.ipynb) |
| 2. Python Quant Toolbox (No pandas) | [GitHub](notebooks/chapter_2.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_2.ipynb) |
| 3. Returns, Risk, and Portfolio Math | [GitHub](notebooks/chapter_3.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_3.ipynb) |
| 4. Time Series Anatomy for Trading | [GitHub](notebooks/chapter_4.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_4.ipynb) |
| 5. Data Pipelines and Feature Engineering | [GitHub](notebooks/chapter_5.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_5.ipynb) |
| 6. Backtesting and Simulation | [GitHub](notebooks/chapter_6.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_6.ipynb) |
| 7. Trend Following | [GitHub](notebooks/chapter_7.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_7.ipynb) |
| 8. Mean Reversion and Pairs | [GitHub](notebooks/chapter_8.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_8.ipynb) |
| 9. Factor Models and Cross-Sectional Trading | [GitHub](notebooks/chapter_9.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_9.ipynb) |
| 10. Volatility Modeling and Risk Targeting | [GitHub](notebooks/chaper_10.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chaper_10.ipynb) |

### Volume II

| Chapter | Notebook |
| --- | --- |
| 11. Supervised Learning for Forecasting Returns | [GitHub](notebooks/chapter_11.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_11.ipynb) |
| 12. Regularization, Hyperparameters, and Model Selection | [GitHub](notebooks/chapter_12.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_12.ipynb) |
| 13. Neural Networks and Deep Learning in Trading | [GitHub](notebooks/chapter_13.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_13.ipynb) |
| 14. Regime Detection and Hidden Markov Models | [GitHub](notebooks/chapter_14.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_14.ipynb) |
| 15. Event-Driven Trading and News/Sentiment | [GitHub](notebooks/chapter_15.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_15.ipynb) |

### Volume III

| Chapter | Notebook |
| --- | --- |
| 16. Portfolio Construction and Optimization | [GitHub](notebooks/chapter_16.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_16.ipynb) |
| 17. Position Sizing, Leverage, and Risk Management | [GitHub](notebooks/chapter_17.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_17.ipynb) |
| 18. Transaction Costs, Slippage, and Microstructure | [GitHub](notebooks/chapter_18.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_18.ipynb) |
| 19. Reinforcement Learning for Trading Decisions | [GitHub](notebooks/chapter_19.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_19.ipynb) |
| 20. Multi-Strategy and Multi-Horizon Systems | [GitHub](notebooks/chapter_20.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_20.ipynb) |
| 21. Model Risk, Explainability, and Robustness | [GitHub](notebooks/chapter_21.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_21.ipynb) |
| 22. Data Governance and Regulatory Context | [GitHub](notebooks/chapter_22.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_22.ipynb) |
| 23. Infrastructure and Implementation Pathways | [GitHub](notebooks/chapter_23.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_23.ipynb) |
| 24. AI-Native Trading Assistants and Agentic Architectures | [GitHub](notebooks/chapter_24.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_24.ipynb) |
| 25. Capstone: Full AI Trading System | [GitHub](notebooks/chapter_25.ipynb) · [Open in Colab](https://colab.research.google.com/github/alexdibol/foundations_algo_trading/blob/main/notebooks/chapter_25.ipynb) |

## Research and investment disclaimer

This collection is for research and teaching only. It does not constitute investment, legal, or regulatory advice or a recommendation to trade. Examples require independent validation and accountable human approval before any use with real capital.

## Use of AI

The author used AI tools to assist with writing, editing, and coding. The author retains full agency over the work and responsibility for its content, code, judgments, and any errors. Readers should independently verify results and implementations.

## License and copyright

Copyright © 2026 Alejandro Reynoso.

Repository materials are distributed under the [MIT License](LICENSE). The volumes carry the author's copyright notice.
