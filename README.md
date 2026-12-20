# All-Lifes

Independent collection of browser-local engineering, cloud FinOps, and personal finance calculators. Every tool runs 100% client-side with zero signup, zero server data uploads, and native localization across 9 languages (`en`, `ko`, `de`, `fr`, `es`, `pt`, `ja`, `id`, `ar`).

Website: [all-lifes.com](https://all-lifes.com/) · X: [@Alllifes77](https://x.com/Alllifes77)

## AI & Cloud Infrastructure FinOps

| Tool | What It Models | Interactive Web App |
|---|---|---|
| **VRAM Bench** | Open-weight LLM weights, GQA KV-Cache, MoE active-param `tok/s`, 36-mo Cloud vs Local GPU TCO | [all-lifes.com/vram-bench/en/](https://all-lifes.com/vram-bench/en/) |
| **LLM FinOps** | 468+ live OpenRouter models, quadratic $O(N^2)$ multi-turn context growth, prompt caching, batch & routing | [all-lifes.com/llm-finops/en/](https://all-lifes.com/llm-finops/en/) |
| **Kubernetes FinOps** | EKS/GKE/AKS node bin-packing, kubelet/DaemonSet overhead, P95 over-request waste & Spot/SP blends | [all-lifes.com/k8s-cost/en/](https://all-lifes.com/k8s-cost/en/) |
| **Cloud Egress** | AWS S3 / GCP / Azure bandwidth egress vs Cloudflare R2 & Backblaze B2 crossover | [all-lifes.com/cloud-egress/en/](https://all-lifes.com/cloud-egress/en/) |
| **DB & Vector Sizing** | PostgreSQL, MySQL, Redis, and HNSW vector index RAM footprint, IOPS & managed cloud cost | [all-lifes.com/db-sizing/en/](https://all-lifes.com/db-sizing/en/) |
| **Composite SLA & DR** | Serial vs parallel composite availability, error budget burn, and multi-region DR break-even | [all-lifes.com/sla-cost/en/](https://all-lifes.com/sla-cost/en/) |

## B2B Compliance, SaaS & Operations

| Tool | What It Models | Interactive Web App |
|---|---|---|
| **SOC 2 / ISO 27001 TCO** | 3-year Year-1 build + Year-2/3 surveillance audit TCO, engineering hours & enterprise deal ROI | [all-lifes.com/soc2-cost/en/](https://all-lifes.com/soc2-cost/en/) |
| **ERP / CRM 5-Yr TCO** | License seat creep, SI implementation multipliers, renewal uplift & payback | [all-lifes.com/erp-tco/en/](https://all-lifes.com/erp-tco/en/) |
| **EOR vs Local Entity** | Global hiring via EOR vs subsidiary headcount break-even & 20-country employer payroll taxes | [all-lifes.com/eor-payroll/en/](https://all-lifes.com/eor-payroll/en/) |
| **SaaS Runway & Unit Econ** | LTV/CAC payback, Rule of 40, net burn multiple & churn sensitivity | [all-lifes.com/saas-runway/en/](https://all-lifes.com/saas-runway/en/) |

## Household Finance, Insurance & Tax (EN / KO)

- **Auto Insurance Claim vs Cash Break-Even & 17c Diminished Value**: [EN](https://all-lifes.com/auto-claim/en/) · [KR](https://all-lifes.com/auto-claim/ko/)
- **Mortgage Refinance Break-Even & Avalanche vs Snowball**: [EN](https://all-lifes.com/debt-refi/en/) · [KR](https://all-lifes.com/debt-refi/ko/)
- **8-Country Estate & Gift Tax Multi-Cycle Simulator**: [EN](https://all-lifes.com/estate-tax/en/) · [KR](https://all-lifes.com/estate-tax/ko/)
- **EV vs Hybrid vs ICE 8-Year TCO & Cold-Weather Range**: [EN](https://all-lifes.com/ev-tco/en/) · [KR](https://all-lifes.com/ev-tco/ko/)
- **Buy vs Rent 30-Year Net Worth & Cap Rate**: [EN](https://all-lifes.com/rent-or-buy/en/) · [KR](https://all-lifes.com/rent-or-buy/ko/)

## Open Reference Code

- [`ai-cloud-finops-formulas`](https://github.com/alllifes77-hue/ai-cloud-finops-formulas): Standalone MIT-licensed Python reference formulas & unit tests for LLM VRAM/KV-Cache, quadratic multi-turn API spend, Kubernetes bin-packing, and composite SLA math.
