<h1 align="center">Query Answering over Linked Data</h1>

<p align="center">
  <i>Completeness is not correctness of intent &mdash; three tests of SPARQL against public knowledge graphs.</i>
</p>

<p align="center">
  <a href="Query%20Answering%20Over%20Linked%20Data.pdf"><img src="https://img.shields.io/badge/paper-PDF-b31b1b" alt="Paper"></a>
  <a href="#licence"><img src="https://img.shields.io/badge/data-CC0-green" alt="Data CC0"></a>
  <a href="https://www.w3.org/TR/sparql11-query/"><img src="https://img.shields.io/badge/SPARQL-1.1-blue" alt="SPARQL 1.1"></a>
  <a href="#endpoints"><img src="https://img.shields.io/badge/endpoints-Wikidata%20%7C%20dblp-orange" alt="Endpoints"></a>
</p>

Linked data promises answers that are complete and checkable; large language models produce answers that are fluent and fast. We test both over two public SPARQL endpoints, verify an LLM's quantitative answer claim by claim, and return `CONSTRUCT` justifications from which every reported count can be independently recovered.
 
**[Read the paper →](Query%20Answering%20Over%20Linked%20Data.pdf)** (5 pages)

## Quick start

```bash
curl -s https://sparql.dblp.org/sparql \
  --data-urlencode "query@queries/q2/05-author-ranking.rq" \
  -H "Accept: text/csv"
```

Or paste any `.rq` file into [query-next.wikidata.org](https://query-next.wikidata.org)
(Q1) or [sparql.dblp.org](https://sparql.dblp.org) (Q2–Q3).

## Results at a glance

**Q1 — Alzheimer's genes in Wikidata.** `88 → 77 → 34 → 3 genes`

| Gene | Drug | Indicated for |
| --- | --- | --- |
| APP | aducanumab | Alzheimer's disease |
| PTK2B | defactinib | low-grade serous carcinoma |
| STK24 | bosutinib | leukemia |

Ontology closure vs. string matching over the same 1,230 gene–process pairs:

| | Pairs |
| --- | --- |
| String search for "signal transduction" | 36 |
| Ontology closure (`P279`/`P361`) | 75 |
| Agreed by both | 23 |
| **Closure only (pure inference)** | **52** |
| **String only (all _regulation of_)** | **13** |

The 13 string-only hits are all *regulation of* processes, which the Gene Ontology does not subsume under the process they regulate — the closure is more precise as well as more complete.

**Q2 — ISWC authors in dblp.** `1,711 papers / 25 editions / 68.4 per edition`

| Researcher | Papers | Co-authors |
| --- | --- | --- |
| Axel-Cyrille Ngonga Ngomo | 40 | 77 |
| Jens Lehmann | 39 | 98 |
| Ian Horrocks | 38 | 90 |

An LLM asked the same question was exact to the unit where it cited Springer's catalogue and badly wrong where it cited a third-party aggregator, naming two top authors absent from the top twenty. Both sets of claims arrived in the same format with the same confidence.

**Q3 — justification via CONSTRUCT.**

| | Graph A | Graph B |
| --- | --- | --- |
| Justifies | Ngonga Ngomo: 40 papers | Lehmann: 98 co-authors |
| Triples | 240 | 672 |
| Distinct publications | 40 | 39 |
| Distinct people | — | 99 |

Neither number is asserted in its graph: 40 is the count of distinct `authoredBy` subjects, and the venue breakdown `24 + 10 + 6` recovers it a second way.

## Repository layout

```
Query Answering Over Linked Data.pdf   the paper (5 pages)
 
Queries/        every SPARQL query, in run order
  q1/           Wikidata — entity resolution through to the final query
  q2/           dblp — schema orientation through to co-author counts
  q3/           the two CONSTRUCT justifications
 
Results/        raw endpoint output, unedited
  q1/ q2/       CSV, named to match the query that produced it
  q3/           CSV — the two justification graphs, one triple per row
```

## Endpoints

| | Endpoint | Engine |
| --- | --- | --- |
| Q1 | `https://query-next.wikidata.org/sparql` | QLever |
| Q2–Q3 | `https://sparql.dblp.org/sparql` | QLever |

## Gotchas

Two traps that cost us real time, both documented in the paper:

- **Always `COUNT(DISTINCT ?x)`.** dblp records carry multiple type and stream statements, so `COUNT(*)` roughly doubles the entity count (7,618 vs 3,806).
- **No `FILTER` inside `OPTIONAL` on an outer variable.** Legal SPARQL, but QLever returns zero. Use a plain join with a top-level `FILTER` —  see [`Queries/q2/06-coauthors.rq`](Queries/q2/06-coauthors.rq).
