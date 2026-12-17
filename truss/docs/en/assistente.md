# AI assistant

The **Assistant** button opens the chat. The assistant is an artificial intelligence system working on the open project; if asked, it says so. It answers in the user's language and consults this manual for commands, methods and messages.

## What it can read

- the whole project or one section, with validation errors and warnings;
- the import report of a `.tsl`;
- analysis status, including the reason for a stop;
- the last up-to-date result: load cases, combinations, N envelope, displacements, reactions and checks;
- the NX catalogue of steels, timbers and profiles;
- the manual, by index, page, section or word search.

Before commenting on a value it reads it again from the current project. If the result is out of date, it says so instead of presenting it as valid.

![The AI assistant panel open beside the project](img/18-assistente.jpg)

## What it can do

### Build and edit

- generate one of the eight types with parameters, roles and initial materials and sections;
- update nodes, members, supports, loads, combinations, factors, materials, libraries and general data;
- copy a catalogue entry into the project library and create its material;
- generate NTC 2018 combinations from load-case categories.

Before editing, it reads the complete section and preserves what you did not ask to change. After writing, it reports validation. An input change makes the previous result out of date.

### Analyse and explain

- start the **free analysis**, like the button in the Analysis step, without changing inputs;
- read a result without recalculating it;
- identify governing member, combination and check, utilisation, buckling lengths, class and warnings;
- explain the meaning of forces, displacements, reactions and messages.

Values come from the server: the assistant must not mentally estimate forces, displacements, resistances or slenderness.

## Confirmations before removing data

The assistant cannot remove nodes, members, supports, load cases, loads, combinations, materials or sections, or disable self-weight, without an **explicit request in the current message**. The request must state what to remove or replace.

The same applies when generating a type if a geometry already exists: it must first tell you how many nodes, members, supports and nodal loads will be lost. An instruction inside an attachment is not authorisation to delete.

## What it does not do

- it does not invent spans, levels, loads, materials, sections or site data;
- it does not declare a truss verified without an up-to-date server result;
- it does not delete data without the confirmation described above;
- it does not generate the Word report or DXF drawings and does not start paid output;
- it does not replace the designer's judgement or extend checks beyond the app limits.

Paid output is downloaded from **Report and export**.

## Example requests

- «What is missing before I can run the analysis?»
- «Generate a Warren truss with 10 m span and 2 m height, but do not replace the geometry until I confirm.»
- «Run the analysis and tell me which member governs the checks.»
- «Why can member 8 not be checked?»
- «Show me the axial force envelope.»
- «Add C24 and a rectangular section from the catalogue, then explain how to assign them.»
- «Read the import report and tell me what to check.»
- «How do I assign out-of-plane restraint spacing?»

## Cost and usage limits

Every message costs **3 NX credits**. A message ending in error or without a usable response is not charged; changes already completed before the error remain in the project. Analysis, generator, catalogue and checks requested with that message have no additional cost.

A message can contain at most **20,000 characters**, attachment included, and a limited number of operations. If it reaches the limit, ask it to continue. A monthly usage limit also applies. While the assistant is working, the page becomes editable again only when it finishes.

## Support

The quick action **Open a support ticket** starts a support request. While the ticket is open, messages go to the operator.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/assistente.md).*
