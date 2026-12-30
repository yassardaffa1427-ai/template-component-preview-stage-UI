# Component Preview Stage UI

A reusable documentation and preview pattern for Framer and React components. Build consistent interactive showcases with live previews, copyable code, variants, responsive layouts, subtle motion, and automatic light and dark themes.

[Read the implementation guide (Bahasa Indonesia)](COMPONENT_PREVIEW.md)

## Example: Contact Dock

The screenshots below show the actual Framer documentation section, from Preview to Variants.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contact-dock-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="assets/contact-dock-light.jpg">
  <img alt="Contact Dock documentation with interactive preview, experience, installation, usage, and variants" src="assets/contact-dock-light.jpg" width="720">
</picture>

[Light mode screenshot](assets/contact-dock-light.jpg) · [Dark mode screenshot](assets/contact-dock-dark.jpg)

## Page structure

| Section | Purpose |
| --- | --- |
| Preview | Interactive demo, Preview / Code tabs, variant and theme controls |
| Experience | A short explanation of the component's behavior |
| Installation | Source code, copy button, and setup instructions |
| Usage | A practical example showing how to configure the component |
| Variants | Individual states and matching code snippets |

## Design principles

- Clean typography, generous spacing, and subtle dividers.
- Semantic color tokens that follow the site's theme.
- Responsive preview panels for desktop and mobile.
- Useful micro-interactions with reduced-motion support.
- Accessible controls and code snippets that reflect real component properties.

## Use this template

1. Copy [COMPONENT_PREVIEW.md](COMPONENT_PREVIEW.md) into the `docs/` folder of your project.
2. Share the guide with your designer or coding agent.
3. Replace the example with your own component, variants, and source code.
4. Bind the page to your project's color styles and verify the release checklist.

Example prompt:

> Follow COMPONENT_PREVIEW.md to build a documentation page for my Framer component. Include Preview, Code, Experience, Installation, Usage, and Variants. Use the existing design tokens, make the interaction functional, and support desktop and mobile.

This repository provides the design and implementation guide with visual examples. The screenshots are references, and the live component source can be supplied by your own project.

## Repository contents

- `COMPONENT_PREVIEW.md` — detailed specification, example configurations, and QA checklist.
- `assets/` — Light and Dark screenshots of the Contact Dock example.

Created by [Yassar Daffa](https://github.com/yassardaffa1427-ai).
