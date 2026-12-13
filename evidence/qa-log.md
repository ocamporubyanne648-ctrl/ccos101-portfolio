# QA Log — CCCS 101 E-Portfolio

- *Live URL:* https://ocamporubyanne648-ctrl.github.io/ccos101-portfolio/
- *Lighthouse Accessibility Score:* 100 (evidence/lighthouse-accessibility.png)
- *HTML & CSS Validation:* Passed (validator-index.png, validator-about.png, validator-domains.png, validator-projects.png, validator-reflections.png, validator-contact.png, validator-css.png)

## 1. Test Matrix

| Page | 1280 px | 768 px | 375 px | 320 px | Keyboard + Skip Link | Second Browser | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| index.html | Pass | Pass | Pass | Pass | Pass | Pass | Verified on live GitHub Pages site |
| about.html | Pass | Pass | Pass | Pass | Pass | Pass | Layout and navigation checked |
| domains.html | Pass | Pass | Pass | Pass | Pass | Pass | Verified at 320 px and desktop |
| projects.html | Pass | Pass | Pass | Pass | Pass | Pass | Verified at 375 px and desktop |
| reflections.html | Pass | Pass | Pass | Pass | Pass | Pass | Layout and links checked |
| contact.html | Pass | Pass | Pass | Pass | Pass | Pass | Layout and links checked |

## 2. Bug Log

| ID | Bug / Issue | Root Cause | Fix Applied | Commit (fix:) | Retest |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BUG-01 | Live URL showed 404 / search query issue during initial check | Site build/publish source or address bar entry needed verification | Confirmed main branch deployment and opened live URL directly in address bar | fix: verify live github pages deployment | Pass |
| BUG-02 | Responsive spacing/layout check on mobile viewports | Small viewports (375 px and 320 px) needed visual verification | Checked responsive rules in css/style.css and captured mobile evidence | fix: refine responsive layout spacing | Pass |