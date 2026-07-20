# Examples of strategies for Addressing DCAT Issues - 2026

This note outlines a few possible approaches for progressing the resolution of the current [DCAT issues tracked on GitHub](https://github.com/w3c/dxwg/issues?q=is%3Aissue%20state%3Aopen%20label%3Adcat). The following strategies are proposed to support decision-making for the next phase of the DCAT activity. The strategies can be conbined or alternated.

## 1. Class-of-Change Issue Labeling

One possible approach is to classify issues according to the [W3C Process Document classes of changes](https://www.w3.org/policies/process/#correction-classes). Since DCAT is already a W3C Recommendation, distinguishing issues by their potential impact on conformance and normativity may help separate changes that can be addressed through editorial maintenance from those that may require re-entry into the Recommendation Track.

This classification enables a first prioritization step by separating non-normative issues, which can be acted upon promptly, from those that may require a longer formal process.

**Proposed GitHub labels**

| Label | Description | GitHub label created |
|---|---|---|
| [editorial-RDF](https://github.com/w3c/dxwg/issues?q=state%3Aopen%20label%3Aeditorial-RDF) | RDF-related issues classified as editorial changes under W3C Process Classes of Change 1 and 2. | yes |
| [editorial](https://github.com/w3c/dxwg/issues?q=state%3Aopen%20label%3AEditorial) | HTML-related issues classified as editorial changes under W3C Process Classes of Change 1 and 2. | yes |
| [ClassOfChange3](https://github.com/w3c/dxwg/issues?q=state%3Aopen%20label%3AClassOfChange3) | Issues that may imply changes under W3C Process Class of Change 3, potentially affecting conformance. | yes |
| [ClassOfChange4](https://github.com/w3c/dxwg/issues?q=state%3Aopen%20label%3AClassOfChange4) | Issues that may imply changes under W3C Process Class of Change 4, potentially introducing a new feature. | yes |

## 2. Sprint-Oriented Issue Labeling

A second approach is to group issues by thematic similarity so they can be addressed in focused sprints. This may help editors and contributors work on clusters of related issues together, especially where issues are interdependent or touch the same part of the specification.

These sprints could later be reflected in GitHub milestones, helping the group track progress and communicate how the specification is evolving over time. The sprint-based approach could also be combined with class-of-change labeling, for example, by treating editorial issues as a natural first sprint.

Some existing labels may already provide a starting point for this kind of grouping.

| Label | Description | GitHub label created |
|---|---|---|
| [ExternalDependency](https://github.com/w3c/dxwg/issues?q=state%3Aopen%20label%3AExternalDependency) | Issues concerning DCAT and third-party vocabularies. | yes |
|  |  |  |

## 3. GitHub Assignees and Volunteer Ownership

A third approach is to encourage self-assignment of issues by editors and contributors, based on prior involvement in the GitHub discussion, relevant expertise, and willingness to help move the work forward. Under this model, assignees (mostly candidate editors) would take responsibility for advancing the discussion and preparing issues for resolution, while other participants could continue to contribute as needed. Once an issue is sufficiently mature, it could be brought to a task force or plenary call for final discussion and agreement.


## 4. ...

## A Pragmatic Starting Point

A pragmatic way to begin may be to review the issue backlog and identify the editorial issues first. This would make it possible to resolve low-process-overhead issues in the short term, while allowing time to define whether broader sprint-based coordination would be useful for the remaining issues. In parallel, candidate editors, goes throw the existing issues figuring out if further similar group
