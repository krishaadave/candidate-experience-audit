# What 117 job ads tell a candidate before they apply

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![checks](https://img.shields.io/badge/checks-7%20per%20posting-B4552F) ![mean%20score](https://img.shields.io/badge/mean%20score-2.7%20of%207-0E2A38)</p>

> ## The average posting answers 2.7 of 7 things a candidate needs.
>
> A seven-check audit of the postings themselves, scored posting by posting, plus the rewrite standard I would hold a job ad to.

> **Data: real and public.** The same 75 live postings collected on 25 December 2026, plus 42 more on 26 December 2026, scored on fields coded by hand. Every posting URL and every coded field is in the dataset in `talent-acquisition-market-study`.

![Postings by candidate-experience score](candidate-experience-scores.png)

## The problem

Candidate experience is usually measured after the fact, with a survey sent to people who already have a reason to be polite. The posting is where the experience starts, and it is the one part a recruiter controls completely.

## The sample

75 live postings collected on 25 December 2026: Indian job boards (Naukri 8, Built In 4, foundit 3, Internshala 3, Apna 2, Shine 1, MNJ 3) and company career pages and applicant tracking boards (51 postings across 43 hosts). A convenience sample of what was live that day, not a designed sample of the market. Every posting URL and coded field is in the dataset in [talent-acquisition-market-study](https://github.com/krishaadave/talent-acquisition-market-study), so any score here can be re-derived.

## What I did

- Wrote seven yes/no checks a candidate needs answered before spending an hour on an application.
- Scored all 75 postings against them, using fields already coded by hand, so the result is reproducible.
- Ranked the postings, read the top and bottom, and wrote a rewrite standard from what separates them.

## Results

| Check | Pass rate |
| --- | --- |
| Salary figure or band published | 13% |
| Response timeline promised | **0%** |
| Freshers explicitly welcome | 25% |
| Does not ask for more than two years | 87% |
| Equal-opportunity statement | 13% |
| Ten requirement bullets or fewer | 64% |
| Under 800 words | 71% |

| Score out of 7 | Postings |
| --- | --- |
| 0 | 2 |
| 1 | 6 |
| 2 | 19 |
| 3 | 34 |
| 4 | 11 |
| 5 | 3 |

## A second day, on the same boards

The 75-posting audit is one day's snapshot. The same boards were collected again on 26 December 2026: 42 postings, 22 from Internshala and 20 from Naukri at the zero-experience filter, coded with the same seven checks and the same rules.

| Check | Day 1, 75 postings | Day 2, 42 postings | Internshala, 22 | Naukri, 20 |
| --- | --- | --- | --- | --- |
| Salary or band published | 13% | 64% | 100% | 25% |
| Response timeline promised | 0% | 2% | 5% | 0% |
| Freshers explicitly welcome | 25% | 52% | 59% | 45% |
| Experience line stated | 80% | 81% | 68% | 95% |
| Equal-opportunity line | 13% | 12% | 0% | 25% |
| Ten bullets or fewer | 64% | 52% | 86% | 15% |
| Under 800 words | 71% | 88% | 91% | 85% |
| Mean score of 7 | 2.73 | 3.52 | 4.09 | 2.90 |

The headline holds and the rest is board-shaped. Not one Naukri posting promises a response timeline and only one Internshala posting does, so the zero-timeline finding survives a second day. Salary disclosure is a property of the board rather than the employer: every Internshala listing publishes a band because the form has a field for it, while three in four Naukri listings publish nothing. Day 2 looks better on salary only because the mix moved towards the board that forces disclosure. Bullet count runs the other way, because Naukri's requirement lists are long.

For a candidate, where a posting is published decides what it tells you. For an employer, a house style applied on every board is what changes this, because no individual recruiter controls the form.

## How it works

```mermaid
flowchart LR
  A[75 coded postings] --> B[Seven candidate-facing checks]
  B --> C[Score each posting<br/>out of 7]
  C --> D[Rank and read<br/>top and bottom]
  D --> E[Findings:<br/>mean 2.7, zero reply promises]
  D --> F[Rewrite standard<br/>8 rules in cost order]
classDef data fill:#0B1F2A,color:#FFFFFF,stroke:none
classDef proc fill:#1B9AAA,color:#FFFFFF,stroke:none
classDef out fill:#FF4D2E,color:#FFFFFF,stroke:none
classDef alt fill:#7B2FF7,color:#FFFFFF,stroke:none
class A data
class B,C,D proc
class E,F out
```

## What's in the repo

| File | What it is |
| --- | --- |
| `candidate-experience-audit.pdf` | Checks, pass rates, score distribution, best and worst, rewrite standard |
| `candidate-experience-scores.png` | Score distribution chart |

## Limitations

The audit scores what a posting contains, not how good the job is, and it cannot see whether the company actually replies. Seven checks is a short instrument: reproducible and fair across boards, but not a validated measure of candidate experience. The rewrite standard has eight items; the eighth (a first-90-days section) is a recommendation and is not scored, because no posting in the corpus has one. The ten-bullet and 800-word thresholds are editorial rules taken from the corpus distribution, not validated cut-offs.
