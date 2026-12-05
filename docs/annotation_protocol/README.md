# Supplementary Method 1. Annotation protocol

Annotation protocol applied to protocol-standardized and protocol-standardized plus additional corpora.

The protocol was developed to standardize entity boundaries and retain only tokens relevant to the target entity.

## Company names

- Annotate the first occurrence of the full company name.
- Exclude abbreviations and acronyms when the full company name is available.
- When only an abbreviated form is present, annotate its first occurrence.
- Annotate only the minimum number of tokens required to identify the company.
- Do not annotate repeated occurrences of the same company within the record.
- Retain legal suffixes when they form part of the identifying company expression, but exclude them under the minimum-span rule where the organization remained unambiguous.

## Line of therapy

- Annotate only words directly relevant to the LoT of the approved drug.
- Exclude unnecessary stop words from the beginning and end of the span.
- For explicit expressions such as first-line, annotate only the relevant LoT expression.
- Annotate each relevant LoT span in multi-therapy approvals.
- Annotate only the first occurrence when the same LoT is repeated within the same context.
- Exclude abbreviations unless they are necessary to preserve the LoT meaning.
- Remove redundant words when another token already communicates the same information.
- Retain negation terms such as not only when they are essential to the meaning.
- Select the minimum continuous span required to preserve the LoT meaning.

[PDF version](Supplementary_Method_1.pdf)

*Reproduced from Supplementary Method 1, page 5 of the supplied Supplementary Data 1 document; wording of the rules is unchanged.*
