# AI Engineer Portfolio — HTML5 Edition

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-0%25-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0%25-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Pages](https://img.shields.io/badge/Pages-15-blue?style=flat&logo=readthedocs&logoColor=white)
![W3C Valid](https://img.shields.io/badge/W3C-HTML5_Valid-success?style=flat&logo=w3c&logoColor=white)

A complete, **15-page multi-page personal portfolio website** engineered exclusively with **semantic HTML5**—built with **zero CSS**, **zero JavaScript**, and **zero external frontend frameworks**.

This project demonstrates end-to-end mastery of native HTML5 document architecture, accessible ARIA landmarks, multi-level data tables, native interactive controls, multimedia embeds, and client-side form validation.

---

## Key Highlights

- **100% Pure HTML5:** Every layout, navigation system, accordion, progress meter, and form control relies strictly on native browser rendering and HTML5 standards.
- **15-Page Multi-Directory Architecture:** Clean separation between the root landing page (`index.html`) and 14 structured subpages (`pages/`).
- **Accessibility & SEO First:** Proper heading hierarchy (`<h1>`–`<h6>`), semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), ARIA attributes, descriptive `<alt>` text, and `<meta>` tags.
- **Zero Dependencies:** Runs directly in any modern web browser with no build tools, bundlers, or external libraries.

---

## Sitemap & Pages Overview

| # | Page | File Path | Core HTML5 Concepts Implemented |
| :--- | :--- | :--- | :--- |
| 01 | **Home** | `index.html` | Two-column layout table, hero section, semantic landmarks, root-relative navigation |
| 02 | **About** | `pages/about.html` | Full `<h1>`–`<h6>` hierarchy, `<ol>`, `<ul>`, `<dl>`, `<blockquote>`, `<cite>` |
| 03 | **Skills** | `pages/skills.html` | 35+ skills categorized via nested lists, `<dl>`/`<dt>`/`<dd>`, `<meter>`, `<progress>` |
| 04 | **Projects** | `pages/projects.html` | 6 categorized AI/ML/Data/Web project cards using `<article>`, `<figure>`, `<figcaption>` |
| 05 | **Project Details** | `pages/project-details.html` | Full technical documentation, architecture diagram, `<pre><code>` blocks, benchmark table |
| 06 | **Education** | `pages/education.html` | Complex `<table>` with `<caption>`, `<colgroup>`, `<thead>`, `<tbody>`, `<tfoot>`, `colspan`, `rowspan` |
| 07 | **Experience** | `pages/experience.html` | Chronological internships & training using `<time datetime="...">` and `<address>` |
| 08 | **Achievements** | `pages/achievements.html` | Verified certifications, hackathon honors, and milestones with `<figure>` |
| 09 | **Resume** | `pages/resume.html` | Structured CV layout with direct PDF download (`<a href="..." download>`) |
| 10 | **Blog** | `pages/blog.html` | Categorized engineering articles with `<header>`, `<footer>`, `<time>`, and `<mark>` |
| 11 | **Blog Details** | `pages/blog-details.html` | Deep-dive technical article on RAG with code snippets, citations, and `<aside>` |
| 12 | **Contact** | `pages/contact.html` | Full HTML5 form with `<fieldset>`, `<legend>`, `<datalist>`, `<optgroup>`, `<output>`, and native validation |
| 13 | **FAQ** | `pages/faq.html` | 10 interactive accordions built with native `<details>` and `<summary>` (zero JS) |
| 14 | **Gallery** | `pages/gallery.html` | Responsive `<picture>`/`<source>` art direction, `<audio>`, `<video>`, and `<track>` captions |
| 15 | **404 Error Page** | `pages/404.html` | Custom recovery page with `noindex` metadata and `<noscript>` demonstration |

---

## Project Folder Structure

```text
ai-engineer-html-portfolio/
│
├── index.html
├── README.md
│
├── 📂 pages/
│   ├── about.html
│   ├── skills.html
│   ├── projects.html
│   ├── project-details.html
│   ├── education.html
│   ├── experience.html
│   ├── achievements.html
│   ├── resume.html
│   ├── blog.html
│   ├── blog-details.html
│   ├── contact.html
│   ├── faq.html
│   ├── gallery.html
│   └── 404.html
│
└── 📂 assets/
    ├── images/
    │   ├── profile.png
    │   ├── projects/
    │   └── certificates/
    ├── videos/
    └── documents/
    └── resume.pdf
