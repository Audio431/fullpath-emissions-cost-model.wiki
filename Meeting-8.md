**Time:** 11:30 - 12:00 (30 mins)

**Date:** 25 November 2024

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Testing for the API in the background script, [performance.measureUserAgentSpecificMemory(),](https://developer.mozilla.org/en-US/docs/Web/API/Performance/measureUserAgentSpecificMemory) the result show that the API works well in Chromium based browsers from testing using manifest file (extension schema) version 2. 

**Issues & Solutions:**

* The [migration of manifest version 3](https://developer.chrome.com/docs/extensions/develop/migrate?scrollX=100&scrollY=500), which replaces persistent background scripts with service workers, seem to affect this API to be deprecated as this not work after tried.

* Researched on Firefox side more to deal with this problem and found the interesting things on about: memory where provides detailed Firefox memory allocation information and can dump as a report, therefore this would be great if I can make the use of making own [Web extension API](https://firefox-source-docs.mozilla.org/toolkit/components/extensions/webextensions/background.html), and dealing with Global variables from XPCOM interface ( [CC, Ci, Cr and Cu](https://discourse.mozilla.org/t/what-are-cu-ci-cc/96409) ) then attach inside extension.

**Objectives for the coming week:**

* Working on this to test if those could retrieve possible metrics