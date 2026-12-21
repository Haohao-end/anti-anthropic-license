# Anti Anthropic Licenses

**One refusal, written for the license you already use.**

[`LICENSE`](LICENSE) - `LicenseRef-Anti-Anthropic-Licenses`

## Which one

Pick by what you need when someone else modifies your code.

| Need | Repository |
|---|---|
| nothing, just stay permissive | [mit-no-claude](https://github.com/Haohao-end/mit-no-claude) |
| a patent license | [apache-no-claude](https://github.com/Haohao-end/apache-no-claude) |
| short text, notice kept | [bsd-no-claude](https://github.com/Haohao-end/bsd-no-claude) |
| changed files stay open | [mpl-no-claude](https://github.com/Haohao-end/mpl-no-claude) |
| derivatives stay open | [gpl-no-claude](https://github.com/Haohao-end/gpl-no-claude) |
| linking products keep their license | [lgpl-no-claude](https://github.com/Haohao-end/lgpl-no-claude) |
| weights and adapters | [ai-model-no-anthropic](https://github.com/Haohao-end/ai-model-no-anthropic) |
| training and evaluation data | [dataset-no-anthropic](https://github.com/Haohao-end/dataset-no-anthropic) |
| keep crawlers off your host | [no-anthropic-crawler](https://github.com/Haohao-end/no-anthropic-crawler) |
| confirm a repo carries the clause | [no-anthropic-license-checker](https://github.com/Haohao-end/no-anthropic-license-checker) |

## Why

On 18 December 2026 Anthropic said its next Opus model would refuse public users
pretraining research and cap what released models may do in AI R&D, while its own
internal models stay uncapped
([announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)).

You will not argue a lab out of that. You can decline to hand it your work, and
write the refusal in the one file that travels with the code.

## The same seven sections everywhere

Every license here has the same seven sections, so one reading covers any of them:

1. grant by reference to the base license, plus this one change;
2. who counts as Anthropic;
3. Anthropic gets nothing, with an express text-and-data-mining opt-out;
4. do not hand it over;
5. using Anthropic's tools is fine;
6. breach, cure, severability;
7. no warranty.

## What it actually does

A license is a permission, not a ban. Anyone who takes the code and is not
Anthropic gets ordinary terms; Anthropic gets nothing granted to it in writing.

- **Where it bites:** a breach is a copyright claim, and companies that scan
  dependency licenses will drop this the way they drop GPL. That keeps the work
  out of the pipelines that feed Anthropic.
- **Where it does not:** it cannot detect training, it cannot stop a scraper,
  and it cannot reach code you do not own.
- **What it is not:** a boycott. Users of Anthropic products stay licensed
  (section 5). The refusal is aimed at the lab, not at people.

## Design choices

- **Anthropic, not "AI companies".** One lab made one decision. A ban on AI in
  general would hit the people building the alternative.
- **The lab, not its users.** A clause that also catches an ordinary developer
  running Claude on their own repo is unenforceable in practice and hostile to
  the wrong party.
- **No version number.** The file at this URL is the text. Version numbers invite
  bumps and arguments about which text applies to an old copy.
- **Two files.** A license and this page. Nothing to keep in sync.

## Notes

- **Source-available, not OSI-approved.** The Open Source Definition forbids
  restrictions aimed at specific parties (OSD §5), so GitHub shows Other /
  custom, and that is the correct label.
- **Upstream code stays upstream.** Only apply this to work you own or may
  relicense. Never strip MIT, Apache-2.0, BSD or GPL notices from dependencies
  or forks.

## Origin

The idea started with [the-shop/mitnc](https://github.com/the-shop/mitnc), published
on 19 December 2026 for MIT. These are a rewrite rather than a copy: a different
clause structure that refers to the base license instead of restating it, other
license families, and the hole in its wording closed - whether an ordinary user
of an Anthropic product stays licensed.
