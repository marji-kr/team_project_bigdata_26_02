# 금융 머신러닝 (Financial Machine Learning) 연구 동향 보고서

- 생성: 2026-12-07 07:37 · 분류 방식: **keyword**
- 데이터: arXiv API, 2026-03 ~ 2026-12 (10개월), 논문 584건
- 월별 비중은 LLM 이 아니라 코드로 계산 (해당 월 논문 수 대비 비율)

## 1. 월별 논문 수

![monthly counts](../figures/monthly_counts.png)

## 2. 주제별 월별 비중

![topic share](../figures/topic_share.png)

| 주제 | 논문 수 | 전체 비중 | 26-03 | 26-04 | 26-05 | 26-06 | 26-07 | 26-08 | 26-09 | 26-10 | 26-11 | 26-12 | 전반→후반 (%p) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 포트폴리오·자산배분 | 122 | 20.9% | 20% | 23% | 18% | 20% | 24% | 25% | 20% | 20% | 10% | 0% | +0.4 |
| 수익률·가격 예측 | 101 | 17.3% | 20% | 15% | 26% | 16% | 8% | 15% | 20% | 16% | 25% | 0% | -1.3 |
| 금융 텍스트·감성·대체데이터 | 95 | 16.3% | 11% | 17% | 16% | 15% | 22% | 17% | 20% | 20% | 10% | 20% | +1.0 |
| 트레이딩·시장 미시구조 | 55 | 9.4% | 8% | 3% | 7% | 11% | 12% | 10% | 10% | 12% | 20% | 40% | +3.8 |
| 신용·사기탐지·은행 | 45 | 7.7% | 12% | 5% | 8% | 9% | 3% | 9% | 10% | 0% | 15% | 20% | +1.1 |
| 기타 | 44 | 7.5% | 10% | 8% | 6% | 6% | 9% | 6% | 10% | 12% | 10% | 0% | -0.4 |
| 파생상품 가격결정·헤징 | 36 | 6.2% | 6% | 6% | 4% | 6% | 9% | 5% | 0% | 12% | 5% | 20% | -0.1 |
| 리스크·변동성 | 33 | 5.7% | 4% | 11% | 7% | 6% | 8% | 3% | 0% | 4% | 0% | 0% | -4.5 |
| 암호화폐·DeFi | 29 | 5.0% | 5% | 8% | 2% | 5% | 3% | 9% | 0% | 4% | 5% | 0% | +2.4 |
| 자산가격결정·팩터 | 18 | 3.1% | 4% | 6% | 3% | 4% | 1% | 2% | 10% | 0% | 0% | 0% | -1.8 |
| 거시경제·정책 | 6 | 1.0% | 1% | 0% | 3% | 0% | 1% | 1% | 0% | 0% | 0% | 0% | -0.6 |

> ⚠️ 논문이 30건 미만인 달은 비중이 크게 흔들리므로 해석에 주의: 2026-09 (10건), 2026-10 (25건), 2026-11 (20건), 2026-12 (5건)

## 3. 증가·감소 주제

**증가**: 트레이딩·시장 미시구조 (+3.8%p, 기울기 +2.57%p/월), 암호화폐·DeFi (+2.4%p, 기울기 -0.37%p/월), 신용·사기탐지·은행 (+1.1%p, 기울기 +0.70%p/월)

**감소**: 리스크·변동성 (-4.5%p, 기울기 -0.88%p/월), 자산가격결정·팩터 (-1.8%p, 기울기 -0.44%p/월), 수익률·가격 예측 (-1.3%p, 기울기 -0.87%p/월)

## 4. 주제별 요약과 근거 논문

### 포트폴리오·자산배분 (122건)

근거 논문:
- (2026-10) [FARO: Function-Space Adaptive Return-to-Risk Optimization via Cross-Block Equal-Risk-Contribution Budget Allocation](http://arxiv.org/abs/2610.40858v1)
- (2026-11) [StockASkill: A Local-First AgentSkill for Intelligent Stock Selection](http://arxiv.org/abs/2611.09528v1)
- (2026-11) [Internalizing Investment Mandates: A Neurosymbolic RL Approach to Portfolio Allocation](http://arxiv.org/abs/2611.17329v1)

### 수익률·가격 예측 (101건)

근거 논문:
- (2026-11) [When Price Charts Rhyme: Historical Visual Retrieval for Stock Return Prediction](http://arxiv.org/abs/2611.23723v1)
- (2026-11) [A Methodologically Rigorous Benchmark of Linear Regression,RNN, and LSTM for S&P 500 Forecasting:Identifying Sources of Performance Inflation in Financial DeepLearning](http://arxiv.org/abs/2611.27978v1)
- (2026-11) [Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation](http://arxiv.org/abs/2611.37390v1)

### 금융 텍스트·감성·대체데이터 (95건)

근거 논문:
- (2026-11) [When Multi-LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings](http://arxiv.org/abs/2611.37296v1)
- (2026-11) [From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM-Extracted Financial Disclosures](http://arxiv.org/abs/2611.37293v1)
- (2026-12) [LLMs for Reliable and Robust Emotion Annotations in Financial Corpora](http://arxiv.org/abs/2612.07863v1)

### 트레이딩·시장 미시구조 (55건)

근거 논문:
- (2026-11) [Who Should Be on the Panel? Task-Conditioned Persona Selection for LLM Trading Agents](http://arxiv.org/abs/2611.18150v1)
- (2026-12) [The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](http://arxiv.org/abs/2612.05866v1)
- (2026-12) [BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion](http://arxiv.org/abs/2612.07868v1)

### 신용·사기탐지·은행 (45건)

근거 논문:
- (2026-11) [A Capability Framework for Evaluating Agentic AI Platforms in Regulated Enterprises](http://arxiv.org/abs/2611.24039v1)
- (2026-11) [JevRisk: Zero-Shot Financial Risk Assessment with a Language Decision Model](http://arxiv.org/abs/2611.26999v1)
- (2026-12) [Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection](http://arxiv.org/abs/2612.06476v1)

### 기타 (44건)

근거 논문:
- (2026-10) [The psychophysics of affect in large language models](http://arxiv.org/abs/2610.40985v1)
- (2026-11) [Alignment by Socialization: Learning Tradeoffs Under Selection](http://arxiv.org/abs/2611.18531v1)
- (2026-11) [ProvenanceTrace: Atomic Claim Verification Across Financial and Open-Domain AI Systems](http://arxiv.org/abs/2611.36371v1)

### 파생상품 가격결정·헤징 (36건)

근거 논문:
- (2026-10) [Neural Network Methods in the 2BSDE Formalism for Solving the High-Dimensional Black--Scholes Equation with Transaction Costs](http://arxiv.org/abs/2610.41019v1)
- (2026-11) [LLM Agent Performance on Obfuscated Financial Data](http://arxiv.org/abs/2611.37177v1)
- (2026-12) [Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human](http://arxiv.org/abs/2612.05183v1)

### 리스크·변동성 (33건)

근거 논문:
- (2026-08) [Beyond Forecasting: Recasting Volatility Control as a Routing Problem](http://arxiv.org/abs/2608.10375v1)
- (2026-08) [Asymptotically-informed neural networks for Black-Scholes implied volatility computation](http://arxiv.org/abs/2609.05491v1)
- (2026-10) [A Distributional Framework for Behavioral Characterization and Risk Management of Large Language Models](http://arxiv.org/abs/2610.12718v1)

### 암호화폐·DeFi (29건)

근거 논문:
- (2026-08) [An Open-Source, Event-Driven Pipeline for Cryptocurrency Market Data: Ingestion, Forecasting, and On-Chain Fraud Detection](http://arxiv.org/abs/2608.29973v1)
- (2026-10) [OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport](http://arxiv.org/abs/2610.12375v1)
- (2026-11) [Harvesting Expert-Parallel Bubbles for Fine-Tuning](http://arxiv.org/abs/2611.24496v1)

### 자산가격결정·팩터 (18건)

근거 논문:
- (2026-08) [Cross-Sectional Heterogeneity in LSTM Networks for Financial Time Series](http://arxiv.org/abs/2608.05755v2)
- (2026-08) [AlphaSeek: Trajectory-Level Self-Iterative Factor Mining Framework for Multi-Source Financial Data](http://arxiv.org/abs/2608.13913v1)
- (2026-09) [AlphaDiverse: Post-Training Local Quantitative Research Agents for Diverse Exploration in Alpha Factor Mining](http://arxiv.org/abs/2609.29014v1)

### 거시경제·정책 (6건)

근거 논문:
- (2026-05) [Deep Least Squares Monte Carlo methods for the valuation of variable annuities with guarantees](http://arxiv.org/abs/2605.27182v1)
- (2026-07) [Augmenting Fundamental Analysis with Large Language Models: A RAG-Based System for Generating Investor Briefs](http://arxiv.org/abs/2607.09121v1)
- (2026-08) [Can LLMs Take the Pulse of the Economy? A Real-Time Evaluation of LLM Nowcasts on Macroeconomic Indicators](http://arxiv.org/abs/2608.30110v1)

## 5. 방법론 비중 (보조)

![method share](../figures/method_share.png)

| 방법론 | 26-03 | 26-04 | 26-05 | 26-06 | 26-07 | 26-08 | 26-09 | 26-10 | 26-11 | 26-12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 전통 ML(트리·선형·SVM) | 5% | 5% | 4% | 3% | 8% | 9% | 0% | 0% | 0% | 0% |
| 딥러닝 시계열(Transformer·RNN 등) | 30% | 29% | 26% | 19% | 30% | 17% | 10% | 28% | 15% | 20% |
| 생성모델(Diffusion·GAN·VAE) | 5% | 5% | 5% | 6% | 0% | 3% | 10% | 0% | 5% | 0% |
| 그래프 신경망 | 2% | 0% | 0% | 0% | 3% | 1% | 0% | 0% | 0% | 0% |
| LLM·생성형 에이전트 | 37% | 48% | 51% | 54% | 41% | 53% | 70% | 56% | 60% | 60% |
| 기타/통계·이론 | 14% | 6% | 8% | 6% | 7% | 10% | 10% | 4% | 5% | 20% |
| 강화학습 | 7% | 8% | 6% | 11% | 12% | 8% | 0% | 12% | 15% | 0% |
