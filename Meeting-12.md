**Time:** 13:30PM to 14:00PM (30 minutes)

**Date:** 31 January 2025

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Fixed the user tracking issue.

* Migrated from the prototype to a React-based structure.

* Working on streamlining the relational database (Supabase) as a real-time database to store user interactions and memory usage, as local storage seems insufficient

**Issues & Solutions:**

* Tracking wasn’t working across the new context changes on the website. The bug was caused by the state being sent directly to the content script without being stored in the background, so when the injection was made, the state would reset to not tracking. 

* Streaming Database is fine to implement in this project.
Objectives for the coming week:

* Try Supabase and streamline this if it fit to this system