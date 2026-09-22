# YI - Load Consistency Testing
Testing load time variance and version differences on emulator (BSNES v115+).


- **Testing Method:** Entering stages from the world map and level transitions across different frames using a Lua script.
- **Version Differences:** In-level area loads are identical across all versions. Variations only occur on stage intros between **US (U)** and **Japanese (J)** releases (likely due to text rendering differences):
  - **Stage 6-6:** U is ~4 frames slower on average than J.
  - **Stage 5-4:** U is ~2 frames slower on average than J.
- **Area Load Variance:** Transitions typically show a 1–2 frame natural variance when a music track change occurs:
  - *3-1 Area 2:* 100% consistent across 100 loads.
  - *1-4 Pipe:* Shows a 50/50 split between 208 and 209 frames (likely due to pipe descent mechanics).

Tested on BSNES v115+ core; original console hardware may behave slightly differently (especially J1.2 is an unknown).

---

## Test Results Summary

| Test Case | Sample Size | Min | Max | Avg | Variance | Frequency Distribution |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1-4 Pipe (U1.0)** | 300 | 208 | 209 | 208.50 | 1 frame | **208f:** 150 <br> **209f:** 150 |
| **1-3 Pipe (U1.0)** | 600 | 213 | 215 | 213.96 | 2 frames | **213f:** 163 <br> **214f:** 300 <br> **215f:** 137 |
| **3-6 Cave (U1.0)** | 100 | 215 | 217 | 215.81 | 2 frames | **215f:** 21 <br> **216f:** 77 <br> **217f:** 2 |
| **5-4 Stage Load (J1.0)** | 100 | 431 | 433 | 432.52 | 2 frames | **431f:** 1 <br> **432f:** 46 <br> **433f:** 53 |
| **5-4 Stage Load (U1.0)** | 100 | 434 | 435 | 434.55 | 1 frame | **434f:** 45 <br> **435f:** 55 |
| **6-6 Stage Load (J1.0)** | 300 | 554 | 555 | 554.44 | 1 frame | **554f:** 168 <br> **555f:** 132 |
| **6-6 Stage Load (U1.0)** | 600 | 558 | 560 | 558.56 | 2 frames | **558f:** 267 <br> **559f:** 332 <br> **560f:** 1 |
