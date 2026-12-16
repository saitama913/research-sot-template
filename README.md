# A source of truth for research software

> [!CAUTION]
> **Disclaimer — Use at your own risk**
>
> The copyright holder publishes these materials as a reference for their own project. The holder takes no part in third-party use, does not endorse it and assumes no obligation to provide advice, support, maintenance or updates.
>
> **No warranty.** The guide, examples and templates are provided “as is” without any express or implied warranty. You alone are responsible for assessing their suitability and for the decisions you make and actions you take.
>
> **No liability.** To the fullest extent permitted by applicable law, the authors and copyright holder disclaim all liability for claims, losses or damages arising from these materials, including any use of or reliance on them. See the [MIT License](LICENSE).

**A field guide for people who inherit a decision.** Use it when a result changes, a summary looks wrong, or two people disagree about what work may proceed.

**Edition 1.0.0** · 16 December 2026  
**Publisher** · Owner of the Research SoT Template repository

> On Monday a team chooses a search method. On Tuesday an engineer gets permission to build it. On Thursday the evaluator withdraws the evidence behind the choice. Can the engineer still build it on Friday?

One sentence in the grant changes the answer. The [museum example](examples/INDEXING.md) lets you work it out, then compare the two answers. It also shows what happens when a release manager lifts a pause.

## Check a decision

1. **Name the question.** Who wants to do what, on which version, under which conditions, and as of when?
2. **Find the original.** Locate the decision, its grounds and any permission. Search by record ID and by subject. Include restrictions on the wider system.
3. **Try to overturn your answer.** Look for an amendment, a failed premise, a condition that has fired or a source you cannot inspect. Identify what stays valid.
4. **Explain the result.** Cite the passages that change the answer. Distinguish the recorded choice, the strength of its evidence and what the person may do.

Use the [diagnostic guide](guides/CHECK.md) to investigate a suspected violation. Each check pairs a serious fault with a legitimate case that should survive.

## Start a small record set

A source of truth is a set of designated records and reading rules from which someone can recover a defensible answer for a stated scope and time. One well-maintained issue in a team's tracker can cover several needs. Keep original evidence where it belongs.

| If you need to… | Read | Optional form |
| --- | --- | --- |
| Give a newcomer a starting point | [Why each principle matters](RATIONALE.md) | [Entry guide](templates/ENTRY_GUIDE.md) |
| Explain a choice | [Recording and updating decisions](guides/USAGE.md) | [Decision](templates/DECISION.md) |
| State a grant or restriction | [Two versions of a grant](examples/INDEXING.md) | [Authorization](templates/AUTHORIZATION.md) |
| Assess a disputed result | [Seven principles](PRINCIPLES.md) | [Evidence](templates/EVIDENCE.md) |
| Resolve a disagreement | [Troubleshooting](guides/TROUBLESHOOTING.md) | [Resolution](templates/RESOLUTION.md) |

## Use this as a reference

The seven [minimum principles](PRINCIPLES.md) are numbered M1 through M7. The forms and examples illustrate them. Your team decides which principles to adopt, who maintains its records and who can authorize work.

Choose a fixed edition. Record the version, a permanent link or verified offline copy, the clauses you use, local exceptions, the effective date and the responsible role. The [decision form](templates/DECISION.md) can hold that note. Keep local records private. A later revision of this guide has no automatic effect on your rules.

The guide cannot grant project permissions, validate a scientific result or guarantee a good direction. Its effect on decision accuracy and workload has not been measured.

## AI models used

- **OpenAI GPT-6.3 Astra** helped draft the principles and combine feedback into the guide.
- **Anthropic Claude Opus 5.5** examined how the principles handle withdrawn evidence and later decisions that change only part of an earlier one.
- **Google Gemini 4 Neon** and **Google Gemini 4 Hydrogen** contributed to the review of the principles, including cases with missing records and conflicting evidence.
- **Anthropic Claude Fable 5.2** reviewed an earlier draft of the public guide, its examples and its forms.

The model names come from the owner and the reviewers’ session reports.

## Design precedents and references

The seven principles combine ideas from several fields. The table connects each source to a design choice. The four evidence categories in M4 are this guide’s own formulation.

| Source | How it informed the guide |
| --- | --- |
| [Wilson et al. (2017), *Good enough practices in scientific computing*](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510), §§3a and 5f | **M1, M6** · Give newcomers a short starting point and keep a dated history of changes. |
| [Nygard (2011), *Documenting Architecture Decisions*](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) and the [AWS decision record process](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) | **M2** · Preserve the reasoning behind an earlier choice and point readers to the decision that replaced it. |
| [arc42 §9, Architecture Decisions](https://docs.arc42.org/section-9/) and the [MADR 4.0.0 template](https://raw.githubusercontent.com/adr/madr/4.0.0/template/adr-template.md) | **M3** · Name the main alternative and explain why the chosen option won. |
| [Goodenough, Weinstock & Klein (2012), *Toward a Theory of Assurance Case Confidence*](https://insights.sei.cmu.edu/documents/1222/2012_005_001_28161.pdf) | **M4** · An error in the method can remove support for a claim while leaving the claim itself possible. |
| [Cawley & Talbot (2010), model selection and performance evaluation](https://www.jmlr.org/papers/volume11/cawley10a/cawley10a.pdf) | **M4** · In the museum example, tuning and scoring Birch on the same queries limits what the score tells us about new queries. |
| *Cochrane Handbook*, [chapter 12](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-12) and [chapter 15](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-15) | **M4** · Weigh results together, avoid counting significant findings as votes and distinguish imprecision from evidence against an effect. |
| [W3C PROV-DM (2013), §5.2](https://www.w3.org/TR/2013/REC-prov-dm-20130430/) | **M4, M5** · Trace a quotation or revision to its source before treating two accounts as independent evidence. |
| [NASA Systems Engineering Handbook §6.5](https://www.nasa.gov/reference/6-5-configuration-management/), [Python PEP 1](https://peps.python.org/pep-0001/) and the [Rust RFC life cycle](https://github.com/rust-lang/rfcs#the-rfc-life-cycle) | **M2, M5** · Ask separately who approved a change, who will implement it and who verified what actually changed. |
| [RFC 6410](https://www.rfc-editor.org/rfc/rfc6410.html) and [RFC 7100 §1](https://www.rfc-editor.org/rfc/rfc7100.html) | **M6, M7** · A document can change status while its text stays the same. A summary can fall behind the decisions it describes. |

### Studies of documentation in practice

- [Shahin, Liang & Li (2014)](https://research.rug.nl/en/publications/do-architectural-design-decisions-improve-the-understanding-of-so/) studied whether recording architectural decisions helps readers understand a design. They measured answer quality and completion time separately.
- [Ernst & Robillard (2023)](https://arxiv.org/pdf/2305.17286) compared two ways of presenting the same architecture. Their study informed the choice to leave the forms optional.
- [Buchgeher et al. (2023)](https://phaidra.ustp.at/api/object/o%3A5493/get) examined how open source projects use decision records. Record counts alone cannot tell us how much maintenance costs.

None of these studies tested this guide or measured its effect on research decisions.

## Reuse

The [MIT License](LICENSE) covers this guide, its examples and the blank forms. The disclaimer above adds no restrictions to the license. Include the copyright and permission notices when distributing copies or substantial portions of this material.

[Edition](VERSION) · [Changes](HISTORY.md) · [File checksums](SHA256SUMS)
