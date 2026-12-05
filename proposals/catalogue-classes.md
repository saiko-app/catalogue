# Catalogue Classes data

The Classes view needs a browse class for each catalogue substance where the evidence supports one. The [pilot](catalogue-classes-pilot-2026-12-05.json) proposes eight individual assignments across five groups. It uses the exact substance IDs and class note locators in the immutable [catalogue-1 release](https://github.com/saiko-app/catalogue/releases/tag/catalogue-1).

## Review and coverage

1. List the distinct substance IDs in the target catalogue and its active supplements. Keep the catalogue version with the review set so the coverage count is reproducible.
2. Select at most one class for an ID. Check the original source field, exact substance identity, revision or frozen response hash, and reuse terms. Record the original label and the proposed browse group. Keep chemical structure, pharmacological use and psychoactive categories distinct during review. A source may describe more than one of these.
3. If the identity is held, the class is absent, sources disagree, or several groups fit and the evidence cannot support one selection, leave the ID unclassified. Review salts, mixtures and broad material entries on their own evidence. Search aliases, product names and name similarity supply no class mapping.
4. Review the selected rows before activation. A draft row has `review: unreviewed`. After independent review, only reviewed assignments enter the app catalogue. Report the classified and unclassified counts before each batch is accepted.
5. Continue in small, auditable batches. Existing attributed class notes are leads. Review the underlying field and any linked identity hold before using one. A source restriction or later withdrawal removes the assignment and restores the fallback.

The pilot derives five plural group labels from the cited [PsychonautWiki](https://psychonautwiki.org/wiki/Copyrights) class fields. It credits PsychonautWiki contributors and retains [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The frozen record and exact field are pinned in each row. The original wiki revision is unknown where the release source records it as unknown.

## App input

The authoring pipeline needs a validated, versioned lookup from the exact catalogue `substance_id` to an optional `class_id`. Each assignment carries its review state and source record. A group has a stable key and a display label. The shared catalogue reader should expose the group and its source without parsing note prose. Stable group keys let the app localize the titles and choose icons without storing either in substance records.

Validate that each assignment uses a currently present substance ID and a defined class key. Refuse duplicate assignments for the same ID. Look up by ID when composing the primary catalogue and supplements, and follow the catalogue's refresh when the version changes. Any substance with no reviewed assignment belongs in **Not classified**, displayed last. Count each ID once. The existing A to Z view continues to use the full inventory. The same lookup can support class browse tiles and a journal filter.
