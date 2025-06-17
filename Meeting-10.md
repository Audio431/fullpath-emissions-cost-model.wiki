**Time:** 13:00PM - 13:30PM (30 minutes)

**Date:**  16 December 2024

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Written the Status report with plan and risks.

**Issues & Solutions:**

* CPU metrics are currently retrieved based on CPU time, but this approach is not a precise method for
determining energy consumption due to the presence of different types of cores in the CPU architecture. Additional information, such as the number of active cores and whether they are efficiency or
performance cores, is required to accurately estimate energy consumption.

* CPUs are designed with different core responsibilities, such as performance cores and efficiency cores, which utilise different amounts of energy may affect the measurement.

* Web browser may have main process & their children, therefore if can looking the main process, could see other processes.

**Objectives for the coming week:**

* Looking into how the web browser work for generating the processes and threads.