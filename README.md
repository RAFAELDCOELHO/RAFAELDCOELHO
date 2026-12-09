# Rafael D. Coelho

17, Fortaleza, Brazil. I build forecasting tools for renewable energy and study how far we can trust what AI coding agents report.

**How I work:** I choose the problem, the design and the rules for evidence. AI coding agents (Claude Code, some Cursor) write most of the code. Every repository says what it does **not** prove, and negative results are published next to the positive ones.

## Written by hand

| Project | What it is |
| :-- | :-- |
| **[ressarcimento-a-mao](https://github.com/RAFAELDCOELHO/ressarcimento-a-mao)** | My own code, no AI writing it: the hourly wind-curtailment reimbursement core (ANEEL REN 1.030) in pure Python, one commit per level. Claude gave hints and wrote the README and tests. It matches my AI-written production system on all 5,832 hours of one plant (Jan to Aug 2025). |

## Energy

| Project | What it is | Honest status |
| :-- | :-- | :-- |
| **[horizonte](https://github.com/RAFAELDCOELHO/horizonte)** | Day-ahead, hour-by-hour wind and solar generation forecasts for Northeast Brazil, with an 80% band, from public data only (ONS and open weather models). Each forecast is written once, before the fact. | In a leak-free backtest (Jan 2025 to Oct 2026) it beats the grid operator's schedule at 2 plants; for the Northeast as a whole the operator still wins. Live scores since 13 Oct 2026 are public, misses included. |
| **[fiel-ancoras](https://github.com/RAFAELDCOELHO/fiel-ancoras)** | Public sha256 and Merkle anchors for a hash-chained archive of Brazilian power-sector open data, with a stdlib-only verifier. | Proves the archive was not rewritten after each anchor date; says nothing about the data itself. |

## Trusting AI coding agents

| Project | Question | Honest status |
| :-- | :-- | :-- |
| **[lastword](https://github.com/RAFAELDCOELHO/lastword)** | What did a coding agent's last run show when it submitted? Rule-based field study of 20,441 public SWE-bench Verified trajectories. | Pre-registered. The blind human check failed (kappa 0.25), so the hypotheses are reported as not confirmed. |
| **[greenlie](https://github.com/RAFAELDCOELHO/greenlie)** | When the test runner lies, do coding agents notice, or pass the lie on? 468 pre-registered episodes. | The labeler failed blind validation (kappa about 0); reported as is. |
| **[exitproof](https://github.com/RAFAELDCOELHO/exitproof)** | A CLI and Claude Code hook that won't let an agent say "all tests pass" unless a green run covers the current files. | Works, stdlib only. New; no users yet. |

## Machine learning from scratch (written by AI agents under my direction)

| Project | What it is |
| :-- | :-- |
| **[tensorforge](https://github.com/RAFAELDCOELHO/tensorforge)** | Deep learning framework from scratch. A real trained GPT checkpoint loads into it, and one training step matches PyTorch (logits, loss, gradients, AdamW). |
| **[PersonaCore](https://github.com/RAFAELDCOELHO/PersonaCore)** | A 13.9M-parameter GPT where personalization lives in the weights, plus a privacy audit of what that memory leaks. The selective-erasure attempt failed, and the failure is published. |

## Also

[brazilfi](https://github.com/RAFAELDCOELHO/brazilfi) and [rfbcalc](https://github.com/RAFAELDCOELHO/rfbcalc) (small PyPI packages for Brazilian finance and tax APIs), [autonomous-hedge-fund](https://github.com/RAFAELDCOELHO/autonomous-hedge-fund), [atena-lang](https://github.com/RAFAELDCOELHO/atena-lang).
