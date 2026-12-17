# Interactive Nursing Mindmap — Interactive Slide Editor

**v2.3.13 · Desktop public beta**

A browser-based authoring tool for interactive educational presentations. Add supplementary explanations and images to hotspots without overcrowding the main slide. Originally developed for nursing education.

## Try it

- [Launch the current slide editor](https://annamju1w-hub.github.io/interactive-nursing-mindmap/)
- [Original single-image editor (legacy)](https://annamju1w-hub.github.io/interactive-nursing-mindmap/hover-editor.html)

The interface is currently in Korean. No account or installation is required.

## Why I built it

While preparing a pediatric oncology presentation as a nursing student in South Korea, I wanted to explain the relationships between disease mechanisms, symptoms, diagnostic procedures, treatments and nursing interventions rather than present isolated facts for memorization.

A conventional slide can become crowded when all supporting material is visible at once. The initial prototype used a mind map with hotspots that revealed additional visual material on demand. Iterative development expanded this into a multi-slide editor while keeping selective disclosure of educational content as its primary purpose.

This is an AI-assisted development project: I defined the educational use case, proposed features and made workflow decisions, while AI assisted with implementation. Educational effectiveness and general usability have not yet been independently established.

## Current features

- Multiple 16:9 slides with creation, duplication and ordering.
- Independent image, text and hotspot objects with adjustable placement.
- Mixed font size, color and bold formatting within a text box.
- Hover popups containing supplementary text and images; click to pin in presentation mode.
- Batch import of images and PDF pages as slides.
- Undo/redo, object clipboard and editing shortcuts.
- Browser-based temporary draft saving and recovery.
- Editable HTML project export and standalone HTML presentation export.
- Presentation navigation by arrow keys, screen-side clicks, mouse wheel and direct page entry.

## Quick start

1. Open the editor on a desktop browser.
2. Create slides or import PDF/image materials in batches.
3. Position images and text; add hotspots and attach supplementary content.
4. Preview the presentation.
5. Save an editable project file for future changes, or export a presentation HTML for viewing.

Downloaded project and presentation HTML files can be opened in a compatible desktop browser. Internet access is required for PDF import because PDF.js is loaded on demand. PDF pages are rasterized rather than converted to editable text. Browser draft recovery is not a substitute for saving a separate project file.

## Current limitations

This is a prototype/public beta, not a production-validated education platform. Desktop Chrome is the primary target. Mobile editing is outside the current scope; mobile viewing, iOS local HTML execution and LMS distribution have not yet been validated. External URL hotspots are planned, not implemented. Real-world PDF compatibility, large-project performance and draft recovery require further testing.

## Development

- [Major development milestones](CHANGELOG.md)
- [Roadmap and validation priorities](ROADMAP.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

The original prototype remains in the repository to preserve the project's development history.

## License

The original software is provided under the [MIT License](LICENSE). PDF.js is an external Apache-2.0 dependency; see the third-party notices. Educational illustrations and imported materials are not covered by the software license. Permission to redistribute third-party illustrations in the historical demonstration has not been independently verified.
