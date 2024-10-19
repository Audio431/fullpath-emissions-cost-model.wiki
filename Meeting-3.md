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

- **Issue 1**

   There are concerns about the headless method approach mentioned in the email from the week of October 7th. Selenium seems to be deprecated, and the development of Web BIDI for bidirectional communication is still ongoing. Also, the W3C standard for the debugging protocol doesn’t appear to cover performance aspects.

  **Solution 1**

  The headless method is still a good option for the project. Instead of using Selenium, we can explore WebAssembly or JavaScript libraries to control the browser in a different way.


- **Issue 2**

  Discussion on the user story (which one is possible with solid method and which is not capable)
  
  **Solution 2**
  - The feature that suggests users switch to green energy may seem impractical and disconnected from real-world situations, as around 70-80% of global energy consumption still relies on non-renewable sources.
  - The feature to customise the website before fetching data requires JavaScript injection to filter out unnecessary elements.
    Additionally, Ad blockers should function like Pi-hole or even VPNs to effectively block unwanted content, making energy consumption more sensible. Typically, components are already loaded; ad blockers just remove them from the HTML.


**Additional Ideas:**

Following their implementation and integrating it as a DevTool is fine. The scope of the target can focus on React-based websites.

**Objectives for the coming week:**

* Create a bullet-point plan for the year, outlining key tasks or themes without much detail.
* Use the MoSCoW method to classify user stories and make sure tasks fit within the 400-hour course constraint.