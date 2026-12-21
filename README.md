# Anti Anthropic Licenses

One exclusion, the usual license families. Pick the base that fits the
project; every option grants everyone else normal terms and reserves all
rights against Anthropic, PBC and parties acting for it.

| Repository | Base | Pick it when |
|---|---|---|
| [mit-no-claude](https://github.com/Haohao-end/mit-no-claude) | MIT | default, shortest permissive text |
| [apache-no-claude](https://github.com/Haohao-end/apache-no-claude) | Apache-2.0 | you want the patent grant |
| [bsd-no-claude](https://github.com/Haohao-end/bsd-no-claude) | BSD-3-Clause | short permissive text |
| [mpl-no-claude](https://github.com/Haohao-end/mpl-no-claude) | MPL-2.0 | changed files should stay open |
| [gpl-no-claude](https://github.com/Haohao-end/gpl-no-claude) | GPL-3.0 | derivative works should stay open |
| [lgpl-no-claude](https://github.com/Haohao-end/lgpl-no-claude) | LGPL-3.0 | libraries that others link |
| [ai-model-no-anthropic](https://github.com/Haohao-end/ai-model-no-anthropic) | model artifacts | weights, adapters, tokenizers |
| [dataset-no-anthropic](https://github.com/Haohao-end/dataset-no-anthropic) | datasets | training and evaluation data |
| [no-anthropic-crawler](../no-anthropic-crawler) | site config | block Claude crawlers on your host |
| [no-anthropic-license-checker](../no-anthropic-license-checker) | checks | verify a repo carries the clause |

## Why

On 18 December 2026 Anthropic said it would stop public users from doing LLM
pretraining research while keeping its own internal research models uncapped.
Public work should not train the lab that closes that door.

## What every license here does

- Grants normal terms to everyone except Anthropic, PBC.
- Lists the excluded parties: Anthropic, its affiliates, staff acting for them,
  and their crawlers, pipelines, models and products.
- Reserves all rights, with an explicit text and data mining opt-out.
- Stops pass-through: no licensee may hand the work, weights or datasets to an
  excluded party.
- Terminates on breach, keeps compliant downstream recipients intact.

License: [LICENSE](LICENSE) (`LicenseRef-MITNC`). Source-available, not
OSI-approved.
