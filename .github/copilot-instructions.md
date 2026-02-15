# AI Coding Guidelines for HTML Learning Project

## Project Overview
This is a personal learning project consisting of standalone HTML pages for practicing web development fundamentals. No frameworks, CSS, or JavaScript - pure HTML5 structure.

## Architecture Patterns
- **Page Structure**: Each HTML file follows a consistent semantic layout:
  ```html
  <header><h1>Page Title</h1></header>
  <main>
    <section><h2>Section Title</h2>...</section>
  </main>
  <footer>...</footer>
  ```
- **File Organization**: HTML files in root directory, images in `Images/` folder
- **Navigation**: No inter-page links; each page is standalone

## Content Patterns
- **Personal Information**: Use `<section>` with `<h2>` headings for main content blocks
- **Lists**: Prefer `<ol>` for ordered content (skills, steps), `<ul>` for unordered (goals, interests)
- **Images**: Reference from `Images/` folder with descriptive alt text
- **Contact Info**: Multiple email addresses listed in `<ol>` under contact sections

## Naming Conventions
- **Files**: Mixed case with spaces (e.g., "day 2.html", "Artificial Intelligence.html")
- **Images**: Mixed case with extensions (.jpeg, .jpg, .png)
- **Alt Text**: Descriptive names for accessibility (e.g., "JOSHUA BARAKA", "DEAD POOL")

## Development Workflow
- **Editing**: Direct HTML file editing in any text editor
- **Preview**: Open HTML files directly in browser (no build step required)
- **Images**: Place new images in `Images/` folder, reference with relative paths

## Key Files
- `index.html`: Main personal portfolio with about me, skills, goals
- `israel.html`: Project introduction and learning goals
- `Artificial Intelligence.html`: AI concepts and applications reference
- `day 2.html`: HTML learning progress documentation

## Quality Standards
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`)
- Include alt attributes on all images
- Maintain consistent heading hierarchy (h1 → h2 → h3)
- Use proper list elements (`<ol>` vs `<ul>`) based on content type</content>
<parameter name="filePath">c:\Users\D3F4U17\OneDrive\Desktop\15R431\PROJECT\.github\copilot-instructions.md