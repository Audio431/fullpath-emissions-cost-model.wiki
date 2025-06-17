**Time:** 11:30AM - 12:00PM (30 minutes)

**Date:** 20 January 2025

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Working on tracking user interactions.

* Found [ process model](https://firefox-source-docs.mozilla.org/dom/ipc/process_model.html) which said about the parent process or main process is responsible for launching all other child processes, and acts as a broker establishing communication between them.

**Issues & Solutions:**

* Since the popup feature of the add-on cannot persist when clicking outside the box, decided to use a side panel instead.

* Memory measurements are taken at specific points in time, considering pulling data during specific events or making it event-driven, such as pulling data when the user clicks or scrolls. Unsure if this affect to make more latency.

**Objectives for the coming week:**
* Develop more on user tracking

* Migrate to React and Webpack Bundler