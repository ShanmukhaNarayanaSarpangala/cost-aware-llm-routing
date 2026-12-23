<div align="center">

<!-- Full-Width Stanford Cardinal Red Banner -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=8C1515&height=130&section=header&text=Cost-Aware%20Multi-Turn%20LLM%20Routing&fontSize=36&fontColor=FFFFFF&fontAlignY=50" width="100%" alt="Cost-Aware Multi-Turn LLM Routing" />

<br/>

<!-- Animated Stanford Red Typing Subtitle -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=8C1515&center=true&vCenter=true&width=760&lines=Stochastic+Multi-Turn+Telemetry+%26+Implicit+Feedback+Framework;Balanced+Random+Forest+%7C+%CE%BA+%3D+0.7685+%7C+Weighted+F1+%3D+0.8812;-20.9%25+Inference+Cost+%7C+-14.0%25+User+Frustration+Rate" alt="Typing SVG" />

<br/>

<p>
  <img src="https://img.shields.io/badge/COST%20REDUCTION--20.9%25-8C1515?style=for-the-badge" alt="Cost Reduction" />
  <img src="https://img.shields.io/badge/FRUSTRATION--14.0%25-FFFFFF?style=for-the-badge&labelColor=555555" alt="Frustration Reduction" />
  <img src="https://img.shields.io/badge/COHEN'S%20KAPPA-0.7685-8C1515?style=for-the-badge&labelColor=555555" alt="Cohen's Kappa" />
  <img src="https://img.shields.io/badge/WEIGHTED%20F1-0.8812-FFFFFF?style=for-the-badge&labelColor=2E2D29" alt="Weighted F1" />
</p>

</div>

---

<img src="https://img.shields.io/badge/OVERVIEW-8C1515?style=for-the-badge" alt="Overview" />

Evaluating Large Language Models (LLMs) solely through static benchmarks or post-hoc LLM-as-a-judge scoring fails to capture real-world operational economics and multi-turn conversational friction. This framework implements a **5-layer Stochastic Multi-Turn Telemetry and Implicit Feedback Framework** that bridges operational telemetry (Time-to-First-Token, throughput, cost) with a four-part implicit feedback taxonomy (*Satisfied*, *Clarification*, *Rephrasing/Correction*, and *Explicit Rejection*).

Across **5,000 multi-provider interaction tuples** (OpenAI, Anthropic, Google, Meta, and Perplexity), a cost-sensitive **Balanced Random Forest** classifier achieves a **Cohen's Kappa of κ = 0.7685** and a **Weighted F1-Score of 0.8812**, driving a Lagrangian-relaxed, sentiment-aware model router that cuts multi-turn inference costs by **20.9%** while reducing user frustration rates by **14.0%**.

---

<img src="https://img.shields.io/badge/5--LAYER%20ARCHITECTURE-8C1515?style=for-the-badge" alt="5-Layer Architecture" />

1. **Layer 1 — Telemetry State Space:** Captures mixed continuous-discrete interaction tuples `(m_i, τ_i, L_p, L_o, t_ttft, ν_i, γ_i, α_i, h_i, c_i)` across 5 ecosystems, modeling quadratic multi-turn input token accumulation `O(γ_i²)`.
2. **Layer 2 — Operational Friction Index (`Φ_i`):** Aggregates hallucination flags, iterative correction loops, instruction adherence deficits, and TTFT anomalies into a deterministic 4-class implicit feedback taxonomy.
3. **Layer 3 — Multi-Modal Feature Engineering:** Combines Z-score standardized numerical telemetry (7 dims) with `ℓ₂`-normalized TF-IDF `n`-gram vectors (`n ∈ [1, 3]`, `V = 2,000`).
4. **Layer 4 — Cost-Sensitive Ensemble Learning:** Trains a **Balanced Random Forest** with inverse-prior class weighting via 5-fold Stratified Cross-Validation.
5. **Layer 5 — Lagrangian-Relaxed Model Routing:** Dispatches incoming queries via a pre-execution policy `π*(q)` that minimizes expected multi-turn cost, latency, and friction risk subject to task-specific frustration tolerances.

---

<img src="https://img.shields.io/badge/BENCHMARK%20RESULTS-8C1515?style=for-the-badge" alt="Benchmark Results" />

### 1. Per-Class Implicit Feedback Classification

| Implicit Feedback Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| `y⁽¹⁾`: Satisfied | 0.912 | 0.934 | 0.923 | 420 |
| `y⁽²⁾`: Clarification | 0.835 | 0.810 | 0.822 | 280 |
| `y⁽³⁾`: Rephrasing / Correction | 0.854 | 0.876 | 0.865 | 180 |
| `y⁽⁴⁾`: Explicit Rejection / Hallucination | 0.920 | 0.905 | 0.912 | 120 |
| **Weighted Average** | **0.885** | **0.884** | **0.881** | **1,000** |

### 2. Quantitative Benchmarking Across Routing Paradigms

| Paradigm | Accuracy | Cohen's κ | F1-Score | Avg. Cost | Frustration Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Static Flagship | N/A | N/A | N/A | $0.0482 | 18.4% |
| Heuristic Router | 0.612 | 0.431 | 0.604 | $0.0385 | 25.4% |
| Lexical-Only | 0.784 | 0.662 | 0.779 | $0.0410 | 16.2% |
| Cost-Only Cascade | 0.741 | 0.598 | 0.735 | **$0.0368** | 21.8% |
| **Proposed (Ours)** | **0.884** | **0.768** | **0.881** | **$0.0381** | **11.4%** |

> **The Cost-Frustration Paradox:** Single-turn cost cascades cut initial token spend by 23.6% but push frustration up to **21.8%** because suboptimal models trigger iterative correction loops (`O(γ_i²)`). Pre-execution sentiment-aware routing lowers mean conversational turns to **`γ̄ = 1.41`** and drops frustration to **11.4%**.

---

<img src="https://img.shields.io/badge/STATISTICAL%20VALIDATION-8C1515?style=for-the-badge" alt="Statistical Validation" />

- **One-Way ANOVA (`F`-Test):** Across provider ecosystems, TTFT latency `F(4, 4995) = 184.3` (`p < 10⁻¹⁵`) and instruction adherence `F(4, 4995) = 96.7` (`p < 10⁻¹⁵`).
- **Chi-Square (`χ²`) Independence Test:** Between predicted feedback classes and observed friction markers, `χ² = 412.6` (`p < 10⁻¹²`, 12 df).
