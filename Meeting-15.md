**Time:** 13:30PM to 14:00PM (30 minutes)

**Date:** 28 February 2025

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Fixed child processes linked to specific threads and monitor CPU time spikes during activities like clicks and refreshes. However, it’s not fully complete yet as still need to track usage on the active tab and send the data to the backend.

* Looked into Network Calculation, and found that it impossble to get actual and reliable information.
Issues & Solutions:

* CPU not fully complete yet as still need to track usage on the active tab and send the data to the backend.

* Network calculation, as this need retrieving specific data center information and their PUE, but it’s not possible. IP address APIs only provide general data, and reverse proxy servers hide the actual server details. Instead, using estimates value from emperical research.

**Objectives for the coming week:**

* Plan to write the dissertation as the deadline is upcoming

* Fix every features as needed to match the requirements