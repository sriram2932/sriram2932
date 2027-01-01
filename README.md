# Hi, I'm Sriram Balasubramanian

I'm a quantity surveyor from Singapore, learning to build software. I'm applying to university to study engineering, and this profile is my portfolio: small, working tools I built from problems I ran into at work.

## How I build

Every project here starts the same way. I hit a problem on site or in a spreadsheet, something slow, fiddly or easy to get wrong, and I build a tool that does it properly. Then I test it, write down how to run it, and say plainly what it can and cannot do. No fake clients, no pretend products. The sample data is made up, the code is real.

## What I'm building

### Cost and pricing

Tools from my quantity surveying work, the part of construction where a wrong number costs real money.

- [CostTrack API](https://github.com/sriram2932/costtrack-api): a working FastAPI service for BOQ items and cost estimates, with auth and rate limiting
- [CostTrack API docs](https://github.com/sriram2932/costtrack-api-docs): developer documentation sample, API reference, CLI help and a how-to guide
- [boq-rate-predictor](https://github.com/sriram2932/boq-rate-predictor): predicts BOQ item rates from past priced items, using a small machine learning model I wrote from scratch in plain Python
- [boq-rate-predictor-v2](https://github.com/sriram2932/boq-rate-predictor-v2): the same idea rebuilt with scikit-learn and PyTorch, comparing ridge, random forest and a neural net with proper train, validation and test splits, and reporting the results honestly
- [tender-compare](https://github.com/sriram2932/tender-compare): a web app that compares priced BOQs across bidders in seconds, ranks them, and flags the rates that sit far from the median
- [boq-compare](https://github.com/sriram2932/boq-compare): the same tender comparison as a command line tool, with like for like totals that leave out items not every bidder priced, so a bidder who left an item out does not look cheaper than they are. 35 tests passing.
- [variation-order-tracker](https://github.com/sriram2932/variation-order-tracker): a variation order register CLI that tracks cost and time impact against the contract sum, with approve and reject decisions, a revised contract sum and completion date, and a Markdown report, with a sample register of 14 variations for a 4-storey block. 54 tests passing.
- [project-cashflow](https://github.com/sriram2932/project-cashflow): an S-curve cashflow forecaster from a BOQ and programme dates, with five spread shapes, retention and net cash, and a forecast against actuals comparison that reads how far ahead or behind the programme the work is, with a sample BOQ of 19 items for a 4-storey block at SGD 12,400,000. 85 tests passing.
-  [quantity-takeoff](https://github.com/sriram2932/quantity-takeoff): a quantity takeoff calculator that measures a dimension sheet by shape, deducts openings, converts concrete to reinforcement weight and excavation to loose volume, adds wastage, rounds order quantities up to pack sizes, and prices the net quantities into a BOQ CSV, with a sample extract of 25 lines for a 4-storey block. 65 tests passing.
-  [excel-boq-automation](https://github.com/sriram2932/excel-boq-automation): turns a priced BOQ CSV into a formatted Excel workbook with live formulas (one sheet per trade, Cover and Summary, contingency and 9% GST inputs, unpriced items flagged), sample grand total SGD 3,986,757.52, 30 tests passing.
-   [progress-claim-tracker](https://github.com/sriram2932/progress-claim-tracker) - Monthly progress claim calculator: certified value, retention with a cap and release, advance recovery, variations, materials on site, deductions and GST, with paid, part paid and overdue tracking. 64 tests passing.
- [claim-letter-generator](https://github.com/sriram2932/claim-letter-generator) - Drafts progress claim and variation order letters from CSV figures after checking the arithmetic: retention with cap, advance recovery, GST, amount payable in figures and words, approved, proposed and rejected variations and the revised contract sum. Errors block the letter. Sample claim SGD 1,877,252.50 payable. 47 tests passing.
- [subcontractor-statement-reconciler](https://github.com/sriram2932/subcontractor-statement-reconciler) - Reconciles a subcontractor statement against certified records line by line and flags every difference with a likely reason. 61 tests passing.
- [rate-library-search](https://github.com/sriram2932/rate-library-search) - Search a construction rate library by keyword, trade and unit, with synonyms, fuzzy matching and an explained score for every result, plus duplicate and stale-rate checks. Sample library of 66 made-up rates, 66 tests passing.

### Planning and project control

- [cpm-scheduler](https://github.com/sriram2932/cpm-scheduler): critical path scheduling from a task list, with a text Gantt chart
- [earned-value-tracker](https://github.com/sriram2932/earned-value-tracker): earned value metrics (CPI, SPI, EAC) from one CSV, so you can see in a minute whether a project is over budget, behind schedule, or both
- [programme-delay-analyser](https://github.com/sriram2932/programme-delay-analyser): compares an updated programme against the baseline, finds the delay in days per activity and which critical activities drive it, checks progress against plan, and writes a short claim narrative
- [risk-register](https://github.com/sriram2932/risk-register): a risk register CLI that scores risks on likelihood and impact, draws the 5 by 5 risk matrix, tracks residual risk after mitigation, and writes a Markdown report, with a sample register of 18 risks for a 4-storey block
- [site-diary](https://github.com/sriram2932/site-diary): a daily site diary CLI that records weather, manpower by trade, progress, deliveries, visitors and issues, and writes a weekly report, with a sample fortnight of 10 days, 258 man-days and 9 issues for a 4-storey block
- [concrete-cure-tracker](https://github.com/sriram2932/concrete-cure-tracker): a curing schedule calculator that works out when curing ends, when formwork and props can come off, and when the 28 day strength check falls due, from the pour date, element type, cement, curing method and temperature, with a register of 8 pours for a 4-storey block. 102 tests passing.
-   [permit-expiry-radar](https://github.com/sriram2932/permit-expiry-radar) - Expiry radar for work permits, safety certificates, licences and insurance. 90/60/30 day warning bands, renewal lead times with action-by dates, owner workload, renewal cost forecast and a calendar export. 52 tests.

### Machine learning and Tamil AI

- [tamil-text-classifier](https://github.com/sriram2932/tamil-text-classifier): classifies Tamil sentences by topic, comparing a TF-IDF logistic regression baseline against a small PyTorch neural net, with honest results on 150 sentences I wrote myself
- [tamil-text-tools](https://github.com/sriram2932/tamil-text-tools): small utilities for Tamil text that count written letters instead of code points, split sentences in mixed Tamil and English text, count word frequency, transliterate between Tamil script and Latin letters in an ISO scheme that round-trips exactly plus a plain Tanglish scheme, sort in traditional Tamil order, and show every use of a word in context, with sample texts I wrote myself. 77 tests passing.
- [tamil-eval-scorer](https://github.com/sriram2932/tamil-eval-scorer): scores Tamil model responses out of 100 for script purity, formal against colloquial register, fluency markers and correctness flags, with Tanglish detection and batch model comparison. 50 tests passing.
- [concrete-strength-predictor](https://github.com/sriram2932/concrete-strength-predictor): predicts concrete compressive strength from mix proportions on the UCI dataset of 1030 lab mixes, comparing ridge, random forest, gradient boosting and a small PyTorch net, with gradient boosting winning at MAE 2.97 MPa on the test set
- [model-serving-api](https://github.com/sriram2932/model-serving-api): serves the BOQ rate predictor over HTTP with FastAPI, with versioned models, strict input validation and a prediction log, so another tool can call the model instead of the command line
- [experiment-tracker](https://github.com/sriram2932/experiment-tracker): logs training runs to SQLite with hyperparameters, metrics and data version, then ranks them and picks the best, so I stop losing results in terminal scrollback
- [data-drift-monitor](https://github.com/sriram2932/data-drift-monitor): checks new data against the training distribution and flags drift per feature with PSI, KS and Wasserstein, plus a baseline snapshot mode, so a model that is quietly going stale gets caught
- [boq-etl-pipeline](https://github.com/sriram2932/boq-etl-pipeline): cleans messy BOQ spreadsheets (CSV and XLSX) into SQLite, with header detection, unit and trade normalisation, a quarantine table for rejected rows and a data quality report, so the models get clean data
- [hand-gesture-recogniser](https://github.com/sriram2932/hand-gesture-recogniser): real-time hand tracking from a webcam with MediaPipe landmarks with my own rule-based finger-pattern classification (peace sign, rock on, open palm, pointing, fist and call me), label smoothing so the text does not flicker, and a no-camera synthetic demo passing 12 of 12 cases. 66 tests passing.

### LLM engineering

These five run without a paid API key, using a local stub for the demo and tests, with a real model as an optional setting. Each README says plainly what the stub can and cannot do.

- [hybrid-rag-reranker](https://github.com/sriram2932/hybrid-rag-reranker): hybrid RAG over 9 sample construction docs, BM25 plus TF-IDF vector search, reciprocal rank fusion, reranking, answers with citations
- [llm-gateway](https://github.com/sriram2932/llm-gateway): one API in front of your models, routes easy vs hard prompts, caches repeats, falls back on failure, tracks cost per request
- [agent-with-guardrails](https://github.com/sriram2932/agent-with-guardrails): an agent with read-only SQL, doc search and a calculator, every call validated first, destructive actions blocked and logged
- [text-to-sql-analyst](https://github.com/sriram2932/text-to-sql-analyst): ask in plain English about a sample BOQ database, it writes the SQL, retries on error, and returns the answer plus the query used
- [llm-eval-harness](https://github.com/sriram2932/llm-eval-harness): test your AI like code, 40 test questions, LLM-as-judge scoring, rerun and compare after every prompt change
- [prompt-rubric-scorer](https://github.com/sriram2932/prompt-rubric-scorer): score AI model responses against a written rubric (accuracy, completeness, tone, Tamil fluency) with weighted scores, a head to head on shared prompts, and rater agreement stats (exact agreement, bias, Cohen's kappa and quadratic weighted kappa). Sample: model-a 81.5 vs model-b 56.8, but model-b wins tone and Tamil fluency; tone is where raters agree least (weighted kappa 0.411 vs 0.894 for accuracy). 36 tests passing

### Sustainability

- [low-carbon-housing-coster](https://github.com/sriram2932/low-carbon-housing-coster): prices a small house two ways at once, cost in SGD and embodied carbon in kgCO2e, compares designs, and recommends the lowest carbon design under a budget. The low-carbon hybrid costs SGD 854 more than the conventional house and saves 13,620 kgCO2e.
- [sustainable-materials-comparator](https://github.com/sriram2932/sustainable-materials-comparator): compares 34 building materials across 9 groups by cost in SGD and embodied carbon side by side, with Pareto sets, swap pricing in SGD per kgCO2e saved, and recommendations under cost, carbon and strength limits. The fly ash concrete swap from OPC is a win-win: SGD 7 cheaper and 100 kgCO2e saved per m3.

### Job search tools

Tools from applying for remote roles alongside National Service, built to check my own applications before I send them.

- [resume-ats-checker](https://github.com/sriram2932/resume-ats-checker): compares a resume against a job advert and scores the match out of 100, with keyword coverage weighted by importance, aliases so BOQ counts as bill of quantities, missing terms listed first, plus sections, evidence and formatting checks, with sample adverts and fictional resumes. 58 tests passing.
- [interview-prep-flashcards](https://github.com/sriram2932/interview-prep-flashcards): flashcards with spaced repetition for AI training interview prep, 36 sample cards across prompt writing, evaluation rubrics, annotation quality, Tamil and localisation, data and privacy and remote work, terminal study sessions with self grading, progress stats and weak card list, Anki export, 68 tests passing.

### Finance

Learning models on sample or simulated data only. No live trading, no financial advice.

- [financial-fraud-detection](https://github.com/sriram2932/financial-fraud-detection): screens company accounts for earnings manipulation with the Beneish M-Score, all eight indices explained in plain words, plus a peer anomaly check against the rest of the sample, with 12 made up companies, 4 flagged, 2 watch and 6 clear. 41 tests passing.
- [private-equity-waterfall](https://github.com/sriram2932/private-equity-waterfall): works a European private equity waterfall (return of capital, preferred return, GP catch-up and carried interest) with a sensitivity table and a clawback check, on sample data. 52 tests passing.
- [merger-arbitrage-calculator](https://github.com/sriram2932/merger-arbitrage-calculator): prices takeover spreads for cash, stock and mixed offers, with annualised return, implied completion probability, break-even probability and expected value at your own estimate, plus sensitivity tables for delay and acquirer price moves, on 8 made up deals. 74 tests passing.
- [order-book-simulator](https://github.com/sriram2932/order-book-simulator): a price time priority limit order book in pure Python, limit and market orders with IOC and FOK, depth, spread and slippage quotes, 52 tests passing.
- [bank-failure-prediction](https://github.com/sriram2932/bank-failure-prediction) - Estimates bank failure risk from capital, bad loans, liquidity and funding ratios. 1,500 made up sample banks, stratified train/validation/test split, cross-validation, logistic regression beat random forest and gradient boosting, test PR-AUC 0.857 with calibration checked. 43 tests.
- [futures-curve-visualiser](https://github.com/sriram2932/futures-curve-visualiser) - Contango, backwardation, humps and seasonal troughs across six sample commodity curves: calendar spreads, roll yield, implied carry, ASCII and SVG charts, scenarios. 84 tests.
- [mbs-pricer](https://github.com/sriram2932/mbs-pricer) - Mortgage pass-through pricing with PSA prepayments: monthly cash flows, price and yield, weighted average life, duration, and negative convexity once prepayments react to rates (premium pool convexity +27 fixed, -132 responsive). 57 tests passing, sample pools only.
- [gamma-exposure-dashboard](https://github.com/sriram2932/gamma-exposure-dashboard) - Dealer gamma exposure by strike from a made up options chain: call and put walls, gamma flip level, hedge flow and a standalone HTML dashboard (net GEX -$1.94bn per 1% move, short gamma, gamma flip 5,033.2, call wall 5,100, put wall 4,900). 54 tests passing, sample data only.
- [cds-pricer](https://github.com/sriram2932/cds-pricer) - Credit default swap pricing from hazard rates: par spread, upfront for standard coupons, CS01, jump to default, implied hazard and a bootstrapped hazard curve. 61 tests passing.
- [market-making-simulator](https://github.com/sriram2932/market-making-simulator) - Bid and ask quoting with inventory limits: naive vs skewed vs Avellaneda and Stoikov strategies across calm, volatile, trending and jumpy made up markets, PnL split into spread capture and inventory mark, adverse selection measured by markout, 64 tests passing. Simulation only, never connected to a live account.
  
## Background

- **Work:** 2 years in construction quantity surveying: cost estimation, bills of quantities, tender documents, contracts
- **Study:** Diploma in Quantity Surveying, BCA Academy of the Built Environment; Higher Nitec in Accounting, ITE College West
- **Languages:** Tamil (native) and English (fluent)
- **Learning now:** Python, SQL, back-end web development, and machine learning with scikit-learn and PyTorch
- **Also:** Google Data Analytics certified; AI training and evaluation work

## Tools I use

Python, Excel, Google Sheets, SQL, Git, Markdown, Cubicost TRB, CostX

## Find me

- LinkedIn: https://www.linkedin.com/in/sriram-2932
