This guide gathers good practices and elements that can help the developers to contribute to this project.

<!--
## Reviews

TODO: explain things about the mandatory reviews. Maybe link the PR workflow directly here.
-->

## Philosophy: Consistency

Each modification of the project must respect our philosophy: consistency. A change to fix an issue or for a new feature must take into account the existing code and propagate the new rules or modification everywhere in the code.

This philosphy is applicable for technical concepts, but also for the rendering, wording and code formatting.

## Issues and Pull Requests

Templates exist for issues and pull requests. They must be used and filled out in details to help with the efficiency of the core team. Too much details is better than no details.

Please don't forget to check all the elements in the lists.

## GitHub Actions (CI)

Continuous integration is put in place thanks to GitHub Actions. Most of these GitHub Actions are executable locally. The detailed commands are available in [our `package.json`](https://github.com/Orange-OpenSource/Orange-Boosted-Bootstrap/blob/main/package.json) in the `scripts` section.

<!--
## Migration guide

TODO
-->

<!--
## Sass and CSS modifications

TODO
- <li>including the "Sass" part using <code>scss-docs</code> shortcode</li>
-->

<!--
## New component

TODO
<li>in <code>/about/overview/#custom-components</code> if it is a new Orange custom component</li>
    <li>in <code>/getting-started/introduction/#components</code> if it is a new Orange custom component that requires JavaScript (and Popper)</li>
    <li>in <code>/customize/overview#csps-and-embedded-svgs</code> if it is a new Orange custom component that includes embedded SVGs in our CSS</li>
    <li>in <code>/forms/validation/?#supported-elements</code> if it is a new Orange custom component that is a form control</li>
    <li>in <code>/forms/overview/</code> if it is a new Orange custom component that is a form control</li>
-->