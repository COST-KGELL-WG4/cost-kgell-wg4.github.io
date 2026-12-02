---
title: "Lost in Translation or Learned from Examples? LLM-based Triple Extraction Across Languages"
kicker: "Mini Challenge #1"
summary: "This challenge investigates whether extracting triples directly from the original language text, translating the text into English before extraction, or providing a few language specific examples improves the quality and source faithfulness of LLM extracted KG triples."
source: "/files/mini-challenge-1.docx"
weight: 1
---

## Research question

How do language choice, few-shot demonstrations, and LLM prompting strategies affect the accuracy and source faithfulness of KG triple extraction?

## Aim

This challenge investigates whether extracting triples directly from the original language text, translating the text into English before extraction, or providing a few language specific examples improves the quality and source faithfulness of LLM extracted KG triples.

## Example of an extracted triple and its supporting evidence

```json
{
  "head": "Sam",
  "relation": "memberOf",
  "tail": "Blue Association",
  "evidence": " Sam joined the Mavi Association in 2022."
}
```

## Challenge design

- One shared domain across all languages
- English and one additional language
- A predefined schema containing 4-5 relation types (e.g., <https://dbpedia.org/page/Scientist>)
- Two or three multilingual LLMs
- 30-40 aligned passages per language:
  - require human annotated reference triples
  - should express equivalent information to enable cross lingual comparisons
- **Cross-lingual representation:**
  - extracted triples and their supporting evidence should retain their original language representations
  - all extracted triples should be converted into common language independent representations (e.g., {Q7186, fieldOfWork, Q413})
    - entity mentions should be mapped to language independent entity identifiers (e.g., Q7186 for Marie Curie in Wikidata)
    - relation expressions should be mapped to a relation defined in the schema (e.g., officialName)

## Experimental constraints

- LLMs must be used for both entity identification and triple extraction
- Participants should explore and compare three extraction strategies:
  - Zero-shot extraction: Extract triples directly from the original text without providing examples
  - Few-shot extraction: Extract triples directly from the original text using a small number of language specific annotated examples (1,3,or 5 examples)
  - English mediated extraction: Translate the original text into English before performing triple extraction
- Extracted triples must be explicitly stated and directly supported by the source text. Extraction should not rely on background knowledge or implicit assumptions.
- Each extracted triple should be accompanied by its supporting evidence from the original text

## Aspects to explore

- Do few-shot examples improve extraction performance compared with zero-shot prompting?
- Do language specific examples reduce extraction errors and improve source faithfulness?
- Does translating the original text into English improve extraction accuracy
- Does English mediated extraction introduce information loss or hallucinated facts

## Deliverables

- An annotated dataset containing passages, reference triples, and supporting evidence spans
- Extraction prompts for all experimental conditions
- LLM raw outputs and language independent representations
- An error analysis comparing language specific, translation based, and few-shot extraction strategies
- A one-page report summarizing the findings including the cases where the experimental approaches fall short and the limitations

## Suggestions for next challenges

- How well do LLMs perform in validating extracted triples when the triples and their supporting evidence are expressed in the same or different languages?
- How accurately and effectively do LLMs map different linguistic expressions of a relation to a shared relation in a predefined schema?
- How does providing ontology labels and relation definitions in the target language or in a different language affect LLM performance and usability in triple extraction?
