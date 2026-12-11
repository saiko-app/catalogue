# Catalogue Classes data

The Classes view needs a browse class for each catalogue substance where the evidence supports one. The coordinator approved the [eight pilot assignments](catalogue-classes-pilot-2026-12-05.json) using their exact IDs and class field locators in the immutable [catalogue-1 release](https://github.com/saiko-app/catalogue/releases/tag/catalogue-1). [Review decision](https://github.com/saiko-app/catalogue/pull/9#issuecomment-7441683025)

## Current coverage

The [base file](catalogue-classes-reviewed-2026-12-05.json) covers **296 classified and 219 unclassified** IDs. With the [TripSit file](catalogue-classes-tripsit-2026-12-05.json), coverage is **409 classified and 106 unclassified** across 515 IDs. Both are exact copies of the files the Saiko app uses, at the `version` each one states. Their `corrections` list every class changed on review, with the reason and sources.

| Why the ID remains unclassified | IDs |
| --- | ---: |
| No eligible exact class source | 83 |
| Class removed on review | 10 |
| No category in the approved class vocabulary | 5 |
| Inactive TripSit record | 4 |
| Existing identity hold | 2 |
| Existing class applicability hold | 2 |
| Total | 106 |

See the [gap list](catalogue-classes-remaining-gaps.md) for familiar entries among them.

## Class keys and precedence

The class keys are `stimulants`, `depressants`, `psychedelics`, `entactogens`, `dissociatives`, `opioids`, `cannabinoids`, `nootropics`, `deliriants`, `hallucinogens`, `eugeroics`, `oneirogens` and `medicines`. **Not classified** is the fallback.

When several eligible source labels map to these groups, choose the first applicable browse group in this order: entactogens, psychedelics, dissociatives, deliriants, opioids, cannabinoids, stimulants, depressants, eugeroics, nootropics, oneirogens, hallucinogens. Each assignment retains its selection rule and the other original labels with their locators. A documented antidepressant, antipsychotic or hypnotic classification can support **Medicines** when there is no eligible class in the precedence list. Review medication roles against an exact cited ingredient source.

## Review and coverage

1. List the distinct substance IDs in the target catalogue and its active supplements. Keep the catalogue version with the review set so the coverage count is reproducible.
2. Select at most one class for an ID. Check the original source field, exact substance identity, revision or frozen response hash, and reuse terms. Record the original label and the proposed browse group. Keep chemical structure, pharmacological use and psychoactive categories distinct during review. A source may describe more than one of these.
3. If the class is absent, or the evidence cannot support a mapped class, leave the ID unclassified. An identity hold withholds a record's own names and class labels, so neither can supply its class. A reviewed source that names the exact substance still can. With no such source, a held ID stays unclassified. Review salts, mixtures and broad material entries on their own evidence. Search aliases, product names and name similarity supply no class mapping.
4. Review the selected rows before activation. A draft row has `review: unreviewed`. After independent review, only reviewed assignments enter the app catalogue. Report the classified and unclassified counts before each batch is accepted.
5. Continue in small, auditable batches. Existing attributed class notes are leads. Review the underlying field and any linked identity hold before using one. A source restriction or later withdrawal removes the assignment and restores the fallback.

The catalogue class notes credit [PsychonautWiki contributors](https://psychonautwiki.org/wiki/Copyrights) and retain [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each row pins the original class field and frozen record. The original wiki revision is unknown where the release source records it as unknown. Ingredient role evidence credits [ChEBI, EMBL-EBI and contributors](https://www.ebi.ac.uk/chebi/about#licensing) under CC BY 4.0.

## Reviewed first-pass coverage

The first pass covered the 511 composed catalogue IDs and the four approved prescription identities, for 515 total. The nine independent Opus 5.5 reviews checked all 507 rows outside the coordinator's pilot. The receipt digest for each review and the digest of the exact reviewed batch are in the [base file](catalogue-classes-reviewed-2026-12-05.json).

| Batch | Classified | Unclassified |
| --- | ---: | ---: |
| Coordinator pilot | 8 | 0 |
| 1 | 37 | 19 |
| 2 | 34 | 22 |
| 3 | 28 | 29 |
| 4 | 24 | 32 |
| 5 | 37 | 19 |
| 6 | 33 | 24 |
| 7 | 32 | 24 |
| 8 | 31 | 25 |
| 9 | 23 | 34 |
| Total | 287 | 228 |

MDMA uses entactogens and retains its stimulant label as evidence. The two added medicine assignments use exact roles for [sertraline](https://www.ebi.ac.uk/chebi/CHEBI:9123) and [amitriptyline](https://www.ebi.ac.uk/chebi/CHEBI:2666). In that pass, levothyroxine and paracetamol stayed unclassified, as did all four held identities. The eugeroics key is defined with zero selected assignments after precedence.

## App input

The authoring pipeline needs a validated, versioned lookup from the exact catalogue `substance_id` to an optional `class_id`. Each assignment carries its review state and source record. A group has a stable key and a display label. The shared catalogue reader should expose the group and its source without parsing note prose. Stable group keys let the app localize the titles and choose icons without storing either in substance records.

Validate that each assignment uses a currently present substance ID and a defined class key. Refuse duplicate assignments for the same ID. Look up by ID when composing the primary catalogue and supplements, and follow the catalogue's refresh when the version changes. Any substance with no reviewed assignment belongs in **Not classified**, displayed last. Count each ID once. The existing A to Z view continues to use the full inventory. The same lookup can support class browse tiles and a journal filter.

## TripSit second pass

The [original reviewed TripSit pass](https://github.com/saiko-app/catalogue/blob/f6909c49f672c2bb08f4b5c3004e2e01a693c554/proposals/catalogue-classes-tripsit-2026-12-05.json)
checked 116 assignments in three independent Opus 5.5 reviews. The
[current TripSit file](catalogue-classes-tripsit-2026-12-05.json) retains 113
assignments and carries the Cannabis category tags as secondary evidence.
Dextromethorphan was already in Dissociatives. Sertraline and amitriptyline were
already in Medicines with exact ChEBI role citations.

The pass uses the frozen [TripSit drug snapshot](https://raw.githubusercontent.com/TripSit/drugs/83670cb6bc8863615fcb9be081c87f061b42dea4/drugs.json)
retrieved on 28 October 2026, SHA-256
`0ba8d7254220f8bf4e24722012b2404460b4756131a0314f223fef62d6505114`.
Each assignment links the exact substance ID to a shipped drug record or a
confirmed structure reference and preserves the original category tags and
locators. TripSit's `empathogen` tag maps to Entactogens. The same precedence
selects one class. Source flags such as `tentative` are retained, and
`inactive` records are excluded. Review covers browse placement and lineage.

## Cannabinoid review

A cited cannabinoid class in the base takes priority over TripSit fallback tags.
The coordinator placed **Cannabis** under **Cannabinoids** based on the FDA's
description of the plant as a source of cannabinoids. TripSit's plant tags are
retained as secondary evidence only. ChEBI's phytocannabinoid classification
supports the distinct **THC** entry. FDA and primary analytical literature
support the Δ8, Δ10 and Δ11 entries. The literature also supports THCB, THCH,
THCP, AB-CHMINACA and AM-2201 under their own reviewed IDs. Only the ten changed
entries were sent for independent review. These assignments specify browse
classes at the existing identity scope. [FDA plant source](https://www.fda.gov/news-events/public-health-focus/fda-and-cannabis-research-and-drug-approval-process)
· [ChEBI THC source](https://www.ebi.ac.uk/chebi/CHEBI:66964)

CBD and nine synthetic cannabinoids already had reviewed classes and keep
their assignments. HHC has no ID in the staged composition. The generic
Cannabinoid and Synthetic cannabinoid pages have no substance assignment.
The identity and applicability holds remain in effect.

Data by **[TripSit](https://combo.tripsit.me/)** under its
[non-commercial terms](../LICENSES/LicenseRef-TripSit-NonCommercial.md).
This information is only a quick overview and reference. Do your own research
before making a decision. Saiko selects and normalizes category tags for
browsing. Keep this data separately removable and carry the credit, backlink
and notice wherever TripSit evidence is shown. Apply the supplement's class
assignments only where the matching base lookup has no assignment. Secondary
evidence carries original source tags and supplies no class key. Omitting the
TripSit data leaves 296 classified and 219 unclassified.
