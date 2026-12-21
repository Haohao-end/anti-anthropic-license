# Anti Anthropic Licenses

**One exclusion, the usual license families.** Pick the base that fits the
project: every option grants normal terms to everyone else and reserves all
rights against Anthropic, PBC and parties acting for it.

License: [`LICENSE`](LICENSE) — `LicenseRef-Anti-Anthropic-Licenses`

## Pick one

| Repository | Base | Pick it when |
|---|---|---|
| [mit-no-claude](https://github.com/Haohao-end/mit-no-claude) | MIT | default, shortest permissive text |
| [apache-no-claude](https://github.com/Haohao-end/apache-no-claude) | Apache-2.0 | you want the patent grant |
| [bsd-no-claude](https://github.com/Haohao-end/bsd-no-claude) | BSD-3-Clause | short permissive text with a notice rule |
| [mpl-no-claude](https://github.com/Haohao-end/mpl-no-claude) | MPL-2.0 | changed files should stay open |
| [gpl-no-claude](https://github.com/Haohao-end/gpl-no-claude) | GPL-3.0 | derivative works should stay open |
| [lgpl-no-claude](https://github.com/Haohao-end/lgpl-no-claude) | LGPL-3.0 | libraries other projects link against |
| [ai-model-no-anthropic](https://github.com/Haohao-end/ai-model-no-anthropic) | model artifacts | weights, adapters, tokenizers, configs |
| [dataset-no-anthropic](https://github.com/Haohao-end/dataset-no-anthropic) | datasets | training and evaluation data |
| [no-anthropic-crawler](https://github.com/Haohao-end/no-anthropic-crawler) | robots.txt and site terms | keep Anthropic crawlers off your host |
| [no-anthropic-license-checker](https://github.com/Haohao-end/no-anthropic-license-checker) | checks | confirm a repo carries the clause |

## Why this exists

On 18 December 2026 Anthropic announced
[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research):
starting with its next Opus model it blocks public users from LLM pretraining
research (data, tokenizers, architectures, optimizers, scaling, at all model
sizes) and caps released models' AI R&D capabilities, while its own internal
research models stay uncapped.

Public work should not train the lab that closes that door.

## What every license here does

- Grants the base license's normal terms to everyone except Anthropic, PBC.
- Names the excluded parties: Anthropic, its affiliates, staff and contractors
  acting for it, and its crawlers, pipelines, models and products when acting
  for it.
- Reserves all rights, with an explicit text-and-data-mining opt-out under
  Article 4(3) of Directive (EU) 2019/790.
- Stops pass-through: no licensee may hand the work, weights or datasets to an
  excluded party, and derivatives keep the exclusion.
- Terminates on breach and keeps compliant downstream recipients intact.
- Leaves ordinary users of Anthropic products licensed: the exclusion limits
  Anthropic, PBC, not its customers.

## Notes

- **Source-available, not OSI-approved.** The Open Source Definition forbids
  restrictions aimed at specific parties (OSD §5), so GitHub shows this as
  Other / custom. It is a source-available license derived from the base named
  above.
- **Third-party and upstream code.** Only apply it to work you own or may
  relicense. Never strip upstream MIT, Apache-2.0, BSD, GPL or other notices
  from dependencies or forks.
- **It restricts Anthropic, PBC, not its users.** People using Anthropic
  products remain licensed; they just cannot act on Anthropic's behalf or hand
  the work to an Excluded Party.

Reference: [the-shop/mitnc](https://github.com/the-shop/mitnc), which started
this family on 19 December 2026.
