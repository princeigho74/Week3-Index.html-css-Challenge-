Naming, Structure & Layout Inspiration (brief)

Project name used in document title: BrightLeaf — short, memorable, suggests growth.

Semantic layout: header → main with sections (hero, features, services, contact) → footer. This is clear for both accessibility and SEO.

Class naming: simple, descriptive (e.g., .hero, .features, .main-nav, .container). Utility-like variables are in :root for easy theming.

Typography & spacing: use line-height and container max-width for good readability on wide screens.


Accessibility & SEO considerations included

Semantic tags and proper heading hierarchy (h1 > h2 > h3).

aria-label on the nav and form for screen reader clarity.

Focus-visible styles for keyboard users (box-shadow on focus).

Meaningful meta description and page title in <head> for on-page SEO.

Link text is descriptive (avoid “click here”).

How to use

1. Save index.html and styles.css in the same folder.

2. Open index.html in a browser — no build steps required.

3. To use an internal stylesheet, copy the contents of styles.css into a <style>...</style> block inside <head> and remove the <link> tag.
