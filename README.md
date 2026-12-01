# HTRC Extracted Features v2.0 Non-Consumptive Boundary Benchmark

**Research Question:** *How much positional entropy is eliminated—and how much local expressive structure becomes recoverable—as progressive HTRC Extracted Features (EF) v2.0 fields are combined?*

## Verified Schema & Copyright-Safe Benchmark Design
Verified against the [HTRC Extracted Features v2.0 Documentation](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0/) and [`htrc/htrc-feature-reader`](https://github.com/htrc/htrc-feature-reader). All experiments run strictly on **6 pre-1923 public-domain literary pages** (*Pride and Prejudice* pp. 1–2, *Frankenstein* p. 57, *Moby-Dick* p. 1, *A Tale of Two Cities* p. 1, and Blake's *The Tyger* p. 42) encoded in exact EF v2.0 JSON-LD.

## 5-Level Ablation Results (Zero Neural LM Prior)

| Level | EF v2.0 Feature Set | Mean Bits Remaining | Bits / Token | % Entropy Eliminated | Effective Branching | ROUGE-2 | ROUGE-L | Line-Boundary Acc. |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **L0** | Unordered token counts only | 432.45 | 4.5243 | 0.00% | 23.30 | 0.0641 | 0.2585 | 1.89% |
| **L1** | + POS tags (`tokenPosCount`) | 379.21 | 3.9621 | 12.42% | 15.77 | 0.1814 | 0.2671 | 1.99% |
| **L2** | + Zone splits (`header`/`body`/`footer`) | 360.85 | 3.7710 | 16.67% | 13.81 | 0.1921 | 0.2868 | 12.04% |
| **L3** | + `lineCount`, `emptyLineCount`, `sentenceCount` | 324.14 | 3.3823 | 25.21% | 10.54 | 0.1784 | 0.2925 | 26.91% |
| **L4** | + `beginCharCount`, `endCharCount`, `capAlphaSeq` | **293.19** | **3.0611** | **32.35%** | **8.49** | **0.2221** | **0.3146** | **57.74%** |

- **Genre Sensitivity:** Stanzaic verse (*The Tyger*) exhibits the sharpest boundary erosion (**42.26%** entropy eliminated; **78.57%** line-boundary accuracy), whereas dense prose (*Frankenstein*) retains stronger protection (**27.48%** eliminated; **42.86%** line-boundary accuracy).

![EF2 Entropy and Line Leakage](charts/01_ef2_entropy_and_line_leakage.png)
![Genre Sensitivity and ROUGE](charts/02_genre_sensitivity_and_rouge.png)
