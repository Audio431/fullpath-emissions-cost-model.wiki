**Time:** 13:30PM to 14:00PM (30 minutes)

**Date:** 7 March 2025

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Websocket in the back-service is fast enough to send resources within a second, which allows the CPU to perform calculations by aggregating CPU time and using the carbon integrity API to compute the actual carbon emissions for the past half hour and the regional forecast for the next half hour. The data provided includes total carbon emissions along with CPU metrics such as average, standard deviation, and median. However, the CPU power consumption still uses a temporary value.

* Calculate network time per roundtrip and computing regional carbon integrity using a similar formula as for the CPU.

* Create simple UI to display those data.

<img width="529" alt="Unknown (4)" src="https://github.com/user-attachments/assets/cf2f51f9-9bfb-4758-b8aa-e0609442e059" />

<img width="529" alt="Unknown (5)" src="https://github.com/user-attachments/assets/a91fdcae-e331-411e-9cd8-da83ee5113ea" />


**Issues & Solutions:**

* CPU utilisation need the hardware information then required API for calculate this: [Boavizta](https://doc.api.boavizta.org/Explanations/boavizta_db/)

**Objectives for the coming week:**

* Pause this developement side
* Begin writing dissertation
