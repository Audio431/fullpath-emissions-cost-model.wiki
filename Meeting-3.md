**Time:** 11:30AM - 12:00PM (30 minutes)

**Date:** 14 October 2024

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in last this week (including week of October 7th):**
* Completed the initial outline of the project, including a user story and a brief description.
* Continued research on profiling and existing tools relevant to the project, including:
  * DevTools of React
  * Gecko Profiler (Firefox)
  * Selenium
  * Puppeteer/Playwright (Debugger library)
* Created a demo using Selenium to assess the data output when using the Performance API from the Chrome Debugging Protocol (CDP).
* Documented the research findings and organised them in the repository’s wiki.

**Issues & Solutions:**

**[Issue 1]**

There are concerns about the headless method approach mentioned in the email from the week of October 7th. Selenium seems to be deprecated, and the development of Web BIDI for bidirectional communication is still ongoing. Also, the W3C standard for the debugging protocol doesn’t appear to cover performance aspects.

**[Solution]**

The headless method is still a good option for the project. Instead of using Selenium, we can explore WebAssembly or JavaScript libraries to control the browser in a different way.

----

**Issue**

Rega

**Objectives for the coming week:**

* 