**Time:** 11:30AM - 12:00PM (30 minutes)

**Date:** 28 October 2024

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**
* Set up CI/CD using [web-ext](https://github.com/mozilla/web-ext/tree/7.1.1), a command-line tool for building, running, and testing web extensions. This checks the linting of manifest.json and runs the extension temporarily in the browser. However, it still requires manual interaction on the web page to access the extension (due to the internal UUID).
* Set up automation to maintain dependencies in Git.

**Issues & Solutions:**
* Since web-ext can’t test how the web extension is used according to user requirements through the command line, there's a need to streamline this process.
Solution: The professor suggested creating a stub for a mock implementation to request the internal UUID (which changes every time the extension is installed). We need to investigate and test if this approach could work.

**Objectives for the coming week:**
* Begin basic implementation of the project extension.
* Test whether the stub solution resolves the issue or find an alternative method to streamline web extension testing.
