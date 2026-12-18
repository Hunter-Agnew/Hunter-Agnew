# Hunter Agnew

**Computer engineer · Automation and machine learning · New York**

I build enterprise automations and the tools that check their work. I use Python and SQL to compare bot logs with database records, so I can spot missed updates and duplicate transactions even when a run reports success.

I studied physics at Siena College and earned my M.S. in Computer Engineering at Columbia University. I’m especially interested in how to test a system when a convincing answer or a successful run can still be wrong.

## Featured projects

### [DealLens](https://github.com/Hunter-Agnew/DealLens)

**How much of an acquisition price depends on cash flows five years from now?**

I built a screening tool that lets you change growth and discount rates, compare a valuation with the seller’s asking price and inspect the cash flows behind it. The offline demo runs **5,000 simulations** on each of eight fictional companies as you explore them.

I [benchmarked four local language models](https://github.com/Hunter-Agnew/DealLens#qwen-review-and-the-1000-document-benchmark) on 1,000 synthetic summaries. Fuzzy matching extracted **371 of 700** valid records. Adding Qwen 3B raised that to **638**, but it also accepted 18 of 300 invalid records. One recurring mistake was treating operating income as EBITDA.

I built a review step that shows the proposed field alongside the source amount and requires confirmation before import. The offline demo uses saved predictions. The Python app can run Qwen locally.

I also [tested S3 version recovery and access settings locally](https://github.com/Hunter-Agnew/DealLens/blob/main/tests/test_storage.py) with boto3 and Moto while blocking outbound connections.

[Download the offline demo](https://github.com/Hunter-Agnew/DealLens/raw/refs/heads/main/DealLens.html) · [View the dashboard](https://github.com/Hunter-Agnew/DealLens/blob/main/docs/dashboard.png) · [Inspect the valuation model](https://github.com/Hunter-Agnew/DealLens/blob/main/web/model.ts)

### [Powerlifting Analytics](https://github.com/Hunter-Agnew/Powerlifting-Analytics)

**What would it take to win a 60-person meet?**

As a competitive powerlifter, I wanted to know how much the answer depends on who shows up. I built an offline dashboard that compares lifters, calculates strength percentiles and replays historical meets. Enter your projected lifts to see your chances of winning your weight class or earning Best Lifter by DOTS.

I tested the simulator on 2025 results using fields from 2022–2024. Across 17,241 class entries, the model’s 90% target beat the strongest remaining rival **90.1% of the time**.

[Download the dashboard](https://github.com/Hunter-Agnew/Powerlifting-Analytics/raw/refs/heads/main/index.html) · [See the simulator](https://github.com/Hunter-Agnew/Powerlifting-Analytics#meet-simulator) · [Review the backtest](https://github.com/Hunter-Agnew/Powerlifting-Analytics/blob/main/methods.md#meet-simulator-and-2025-backtest)

### [SAT Runtime Predictor](https://github.com/Hunter-Agnew/SAT-Runtime-Predictor)

**Can you estimate how long a solver will take before it starts?**

I timed MiniSat on 840 synthetic formulas and held out two problem sizes. A random forest predicted 45% of the 280 held-out runtimes within a factor of two, compared with 23% for a constant median. The largest errors showed how much variation remains between problems with the same dimensions.

[See the timing heatmap](https://github.com/Hunter-Agnew/SAT-Runtime-Predictor/blob/main/results/runtime.svg) · [Inspect the evaluation](https://github.com/Hunter-Agnew/SAT-Runtime-Predictor/blob/main/satbench/evaluate.py) · [Review the timeout test](https://github.com/Hunter-Agnew/SAT-Runtime-Predictor/blob/main/tests/test_measure.py)

### [ChatESP](https://github.com/Hunter-Agnew/ChatESP)

**Can a small language model help engineers learn a system-on-chip platform?**

For my graduate project at Columbia, I fine-tuned Llama 3.2 3B Instruct on 5,346 synthetic examples. I later added a retrieval baseline and a repeatable benchmark so anyone can explore the problem without a GPU.

[![Two paths for one engineering question. BM25 retrieves a stored answer and Llama generates answers with and without an adapter.](https://raw.githubusercontent.com/Hunter-Agnew/ChatESP/main/docs/answer-paths.svg)](https://github.com/Hunter-Agnew/ChatESP)

One revealing failure came from asking about the *delay for a single operation*. The search engine missed the relevant answer until the question used the word *latency*. That example is part of the public test set.

[Try the demo](https://github.com/Hunter-Agnew/ChatESP#try-a-question-in-30-seconds) · [Read the results](https://github.com/Hunter-Agnew/ChatESP/blob/main/docs/results.md) · [Inspect the training code](https://github.com/Hunter-Agnew/ChatESP/blob/main/chatesp/models.py)

## What I work with

| Area | Tools and methods |
| --- | --- |
| Enterprise automation | UiPath, Power Automate, ServiceNow, Python |
| Data quality and reporting | SQL, Oracle, Power BI, reconciliation and exception reporting |
| Application development | FastAPI, PostgreSQL, React, TypeScript |
| Statistical analysis | pandas, NumPy, regression, simulation and backtesting |
| Machine learning | PyTorch, Hugging Face Transformers, QLoRA, model evaluation |

Outside engineering, I compete in powerlifting and founded Columbia University Barbell.
