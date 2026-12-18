# When Markets Learn from Themselves — Interactive Explainer

**Artificial Intelligence, Original Research, and the Informational Role of Prices**
Diego Vallarino · Working Paper · December 2026

**Live page:** `https://YOUR-USERNAME.github.io/when-markets-learn/` *(replace with your GitHub Pages URL)*

---

## About the paper

Artificial intelligence lowers the cost of *processing* public information, not of *producing* new information. The paper shows that, for the informational role of prices, what matters about AI is not how biased its forecasts are but how **predictable** they are.

In a dynamic noisy rational-expectations market where traders choose between costly original research and a cheap AI processor:

- **Invariance (Proposition 1).** Systematic AI distortions make prices less accurate but exactly as informative. These distortions are compressing news, biasing levels, recycling past prices, or abstaining at a known rate. They do no informational damage because an observer who knows the mapping can undo it.
- **What destroys information (Proposition 2).** Information is lost through only two channels. The first is a smaller supply of original research. The second is the *common unpredictable* component of AI behavior. That component can show up in AI errors, which act as noise trading, or in unobserved execution, which garbles the price.
- **Behavioral regret (Proposition 3).** The private value of research contains a regret term, so a *less* accurate AI can crowd research back in. Cheaper AI and better AI have different, possibly opposite, effects on information production.
- **Informational externality (Proposition 4).** Outside users of prices benefit from research they do not pay for, so the private research share can be too high or too low.

**Evidence.**
- Five open-weight language models compress the Bayesian posterior. Linear recalibration removes only 24% of their squared error out of sample.
- DeepSeek-R1 delivers near-exact posteriors with assistance, but it exhausts its token budget in six of nine requests, in some cases after already computing a near-correct answer. Solving is not deciding.
- In 14.6 million Polymarket trades, the price response to order flow is about 70% smaller at average levels of overlapping wallet activity.

**JEL:** D82, D83, G12, G14, G41, O33
**Keywords:** artificial intelligence; price informativeness; information acquisition; noisy rational expectations; large language models; reasoning models; prediction markets

## What the page contains

The page is a single self-contained `index.html` with every chart computed live in the browser from the paper's equilibrium under its calibration (φ = 0.95, R = 0.5, γ = 2, σᵤ = 0.6).

**Simulators and interactive elements:**

| Section | What you can do |
|---|---|
| Two thermometers | See why a biased but predictable measurement can be fully corrected, while an erratic one cannot |
| Market Arena | Simulate the equilibrium price law live. Change AI compression, bias, recycling and the common error, then watch the price, the observer's recovered estimate, 𝓜, V and 𝓓 |
| Recoverability explorer | Plot the recoverable share 1 − V against the AI share, with and without common unpredictable errors |
| Execution-risk lab | See how unobserved random execution makes one price move consistent with two innovations, and measure the information lost |
| Quiz | Guess which AI behaviors destroy information (Table 1 taxonomy) |
| Equilibrium technology simulator | View best responses, stable and unstable fixed points, and the regret share of the research premium |
| Planner | Vary the weight on outside price users and compare the planner's and the market's research share |
| LLM lab | Explore the variance-ratio heatmap for five models and an illustrative recalibration exercise |
| Reasoning trace | Watch an animated, stylized reconstruction of the DeepSeek-R1 execution failure |
| Market evidence | Use the CAD slider to see the price response to flow, plus the CAD/CDD decomposition, local-projection robustness and an out-of-sample forest plot |

The page also includes speaker notes, anticipated Q&A, a glossary of notation and the full reference list.

The simulators reproduce the paper's reported quantities:
- V = 0.2205 and 0.3258
- 𝓓 = 0.0155, 0.1021 and 1.536
- equilibrium AI shares of 50.2%, 46.2%, 0%, 64.3% and 80.5%
- recoverability of 67% → 59% at σε = 1
- an execution-garbling loss of about 1.2–1.5% of the period's revelation

The recalibration lab and the reasoning traces are illustrative reconstructions. All reported statistics come from the paper.

## Presentation mode

| Key | Action |
|---|---|
| `P` | Enter or exit presentation mode (full-screen sections) |
| `←` `→` / `PgUp` `PgDn` | Previous / next section |
| `N` | Show or hide speaker notes |
| `Esc` | Exit presentation mode |

## Running locally

Download `index.html` and open it in any modern browser. Nothing needs to be installed. An internet connection is needed only for web fonts and MathJax, which loads from `cdn.jsdelivr.net` to render equations.

## Publishing with GitHub Pages

1. Create a public repository and upload `index.html` (and this `README.md`) to the root of the `main` branch.
2. Go to **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
3. After a minute or two, the page is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Citation

```bibtex
@techreport{vallarino2026markets,
  author      = {Vallarino, Diego},
  title       = {When Markets Learn from Themselves: Artificial Intelligence,
                 Original Research, and the Informational Role of Prices},
  institution = {Working Paper},
  year        = {2026},
  month       = {December}
}
```

## Contact

Diego Vallarino · diegoval@iadb.org · ORCID [0009-0003-9166-1874](https://orcid.org/0009-0003-9166-1874)

## Disclaimer

The views expressed are solely those of the author, written in a personal academic capacity, and do not necessarily reflect the views of the Inter-American Development Bank, its Board of Directors, or the countries they represent.
