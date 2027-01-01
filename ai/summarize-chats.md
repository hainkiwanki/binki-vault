---
tags: [template]
color: "#f4dc7a"
---
# Summarize ai conversations

Create a thorough and comprehensive summary of this entire conversation as a downloadable raw Markdown (.md) document.

## Documentation requirements

- Include all relevant ideas, requirements, mechanics, systems, decisions, examples, and technical implementation details discussed throughout the conversation.
- Organize everything into clearly numbered sections and subsections.
- Preserve important details, numerical values, terminology, and design decisions.
- Include tables wherever they improve readability.
- Clearly distinguish between:
  - Confirmed decisions.
  - Preliminary ideas and suggestions.
  - Rejected or abandoned ideas.
  - Outstanding questions and unresolved decisions.
- Highlight inconsistencies, potential problems, technical limitations, and edge cases.
- Include a development roadmap and current project status where applicable.
- Do not silently introduce new design decisions or present suggestions as confirmed requirements.
- Make the document self-contained so that another developer or AI can understand the entire project without access to this conversation.

## Diagrams and visualizations

Do not make the document exclusively text-based.

Include relevant Mermaid diagrams directly within the Markdown document, such as:

- Gameplay loops.
- System architecture.
- Flowcharts.
- Progression trees.
- Decision trees.
- Entity relationships.
- State machines.
- Sequence diagrams.
- System dependencies.

Only include diagrams that provide meaningful additional value. Ensure the Mermaid syntax is valid.

## Concept images

Generate multiple relevant concept images that visually represent the ideas discussed in the conversation.

Depending on the project, these could include:

- Gameplay mockups.
- Environment concepts.
- User interface designs.
- System visualizations.
- Progression trees.
- Technical illustrations.
- Character, item, or object concepts.

Respect the project's established visual style and design requirements.

If images were already generated during the conversation, include the relevant existing images as well.

Clearly identify conceptual illustrations as mockups rather than finalized designs.

## File structure and deliverables

Provide two downloadable files:

1. A complete raw Markdown (.md) document containing the summary, tables, Mermaid diagrams, and relative image references.
2. A ZIP archive containing all relevant generated and existing images in an `images/` directory.

Use descriptive filenames for all images.

The resulting file structure should be:

    project_summary.md
    images/
        concept_01.png
        concept_02.png
        concept_03.png

Reference images directly within the Markdown document using standard relative Markdown image syntax:

    ![Descriptive image caption](images/concept_01.png)

Place each image in its relevant section rather than grouping all images at the end.

## Final validation

Before delivering the files:

- Verify that important conversation details have not been omitted.
- Verify that confirmed decisions and suggestions are clearly distinguished.
- Verify that Mermaid diagrams are syntactically valid.
- Verify that all referenced images exist in the ZIP archive.
- Verify that image filenames and relative paths match.
- Identify any remaining inconsistencies or limitations.

Prioritize completeness, accuracy, organization, and visual clarity over brevity.

Provide direct download links to both files in your final response.