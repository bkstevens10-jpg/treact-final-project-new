---
mode: agent
description: "Repair, clean up, and polish a simple frontend landing page in HTML while preserving the intended design and structure."
tools: ["codebase", "editFiles", "search"]
---

# Fix and polish a landing page

Use the current project and the selected HTML file as the source of truth. Treat this as a front-end cleanup and improvement task for a simple marketing/landing page.

## Goal
Improve the page so it is:
- valid HTML
- semantically structured
- visually polished and readable
- accessible
- consistent with the brand/message described in the content

## Inputs
- Target file: the HTML document in the workspace, usually the main page file
- Content context: hero text, navigation, call-to-action, and page sections already present in the document
- Optional constraints: keep the existing brand tone, preserve the intended content, and avoid overbuilding the page

## Instructions
1. Review the HTML structure and identify broken or malformed markup.
2. Fix invalid nesting, duplicate or stray closing tags, missing attributes, and obvious syntax errors.
3. Keep the page content meaningful and improve structure with semantic elements such as header, nav, main, section, footer when appropriate.
4. Ensure all links, images, buttons, and form elements are valid and accessible.
5. Improve readability with consistent spacing, typography, and layout where needed.
6. If styling is missing, add a minimal CSS block or inline styles that support the page instead of rewriting the entire design.
7. Preserve the original intent and age-appropriate educational tone.
8. When the page includes a hero section, make sure the headline, subheadline, and CTA are clear and persuasive.

## Output expectations
Provide a clean, working HTML page and explain:
- what was fixed
- what was improved for accessibility and structure
- any assumptions made for style or copy

## Example prompt invocation
Use this when working on a basic landing page in a project like the current workspace:

"Clean up and improve the HTML landing page in the selected file. Fix invalid markup, preserve the content intent, and make the page more polished and accessible."

## Quality bar
The final page should feel intentional, clean, and production-ready for a small marketing site, without unnecessary complexity.
