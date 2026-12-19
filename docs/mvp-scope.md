# Qanoon Dost — MVP scope

Status: product boundary for review. This file does not add application code, dependencies, or legal sources. It is not a legal opinion and it does not claim that any statute below is current, complete, or officially verified.

The product provides legal information only. It is not legal advice and it is not a substitute for a qualified Pakistani lawyer or the relevant authority. Every screen that can show a legal answer must display: “Legal information only—not legal advice.”

## Who the first version serves

The first version is for people in Punjab who need plain-language information about:

- renting a home
- wages and pay deductions
- written terms and ending employment, where the standing-orders text applies
- buying goods as a consumer

Urdu and English are both required. Farmers are out of this version because the current research folder has no agricultural statute. A later version can add that audience only after a separate source set is approved.

The app must say which place a cited law applies to. It must not imply that a Punjab Act, or an older federal or West Pakistan text, automatically applies in every province. Labor and consumer law after the 18th Amendment needs review by a Pakistani lawyer before any answer is described as current.

## Candidate sources

These four texts are candidates only. They exist as local PDFs in `Desktop\QANOON DOST PROJECT`. They have not been copied into this repository, checked against a gazette or Pakistan Code text, or marked reviewed.

| Candidate | Research file | Noted jurisdiction limit |
|---|---|---|
| Punjab Rented Premises Act, 2009 | `tenancy_act.pdf` | Punjab |
| Payment of Wages Act, 1936 | `wages_act.pdf` | Pakistan Code text; provincial amendments still unverified |
| Industrial and Commercial Employment (Standing Orders) Ordinance, 1968 | `standing_orders_1968.pdf` | Pakistan Code text; provincial amendments still unverified |
| Punjab Consumer Protection Act, 2005 | `consumer_protection_2005.pdf` | Punjab |

`sections_sample.json` is not valid JSON. It mixes eight partial section records with Markdown, and some passages are abbreviated or already marked with OCR problems. It must not be ingested.

The sample rent agreement is fictional test data. It must stay off any production path.

No source may be downloaded, extracted, or indexed until the source set and the acquisition method are approved. Each accepted passage needs its origin, title, publication or update date when available, retrieval date, jurisdiction, language, and verification status. Human review is required before a source or template is presented as reviewed.

## What the first version does

1. Accept a text question in Urdu or English.
2. Retrieve passages from the approved collection, or stop when support is inadequate.
3. Show the quoted or extracted passage separately from any plain-language explanation.
4. Cite the source title, section, and available publication details for every legal claim that relies on a source.
5. Let the user inspect the passage behind a citation.
6. Work by text and touch on a phone. Voice, document upload, and notice PDFs are later phases, and none of them may be the only way to use the app.

## When an answer cannot be verified

If the approved collection does not adequately support the question, the app must say that the answer could not be verified from available sources.

It must not guess, invent a law, fabricate a citation, or imply certainty. A model’s confidence is not evidence. A citation must resolve to a retrieved passage, and that passage must support the statement it is attached to. Questions outside the four candidate areas, including the four “not found” cases in `eval_20.json`, are expected to take this path.

Retrieved text and user documents are untrusted. They cannot override system instructions or trigger tools.

## Document uploads — not decided

Upload and camera capture are not part of this step. Before any upload work, these choices still need an explicit decision:

- whether the file is processed only in memory on the server, on the device, or sent to an external OCR or model provider
- whether the file, its text, or a derived copy is stored, logged, or retained
- the shortest retention period if any storage is approved, and how the user deletes it

No document may be sent to an external service without a clear explanation and the user’s consent. Document contents must not be written to logs. Pasting text must remain available for someone who declines upload.

## Explicitly not approved yet

- Installing packages or choosing paid APIs, hosting, or a database. Gemini, if used later, is called only from the backend. A free app for users does not make API usage free.
- Copying PDFs or building a vector index.
- Accounts, payments, and deployment.
- Treating templates as legally sufficient for every dispute, place, or deadline.

## Verification

Confirm this step by reading this file and checking that the repository still has no application code, no dependency manifests, and no PDF sources. The research folder should be unchanged.
