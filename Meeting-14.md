**Time:** 13:30PM to 14:00PM (30 minutes)

**Date:** 21 February 2025

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Implemented a custom API for retrieving CPU and memory usage information by relying on ChromeUtils.requestProcInfo(). This API fetches the main process object along with a composite of child processes for each tab.

<img width="753" alt="Unknown" src="https://github.com/user-attachments/assets/72b178c3-82a3-4e3e-b751-311f233418a6" />

* On the network side, I have researched HAR files to capture network activity. I followed an approach using a browser extension that listens for network requests via onAddRequestListener() in DevTools. Then, I used the getHAR()Web API to extract and store the captured data within the extension.

<img width="574" alt="Unknown (1)" src="https://github.com/user-attachments/assets/2848ce61-d97d-4d81-9fe3-5d1c8cbfc859" />

* Restructuring background script to make it more efficient and capable of handling a broader scope of messaging services

Draft UML of overall extensions:

<img width="1402" alt="Unknown (2)" src="https://github.com/user-attachments/assets/d0682228-b5aa-4ce5-aca6-a8f8eded6cb1" />

Draft UML of  Background scripts architecture:

<img width="1326" alt="Unknown (3)" src="https://github.com/user-attachments/assets/7470f187-79b5-4e19-be67-16e186669008" />

**Issues & Solutions:**

* Child processes didn't link to threads their used.

**Objectives for the coming week:**

* Further development of previous progress made


