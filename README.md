YEW Type 2553 – DC Voltage Current Standard


This document analyzes a specific portion of the analog diagram of the YEW Type 2553. This analysis was performed to troubleshoot the following problem: the “RANGE” of “1 V” and “10 V” was working properly, while the others (“10 and 100 mV; 1, 10 and 100 mA”) were disabled.
From Fig. 6-2b, U3 is the sample-and-hold (S/H) stage and provides the output voltage, and R32, R33, and R34 provide a divider by 10 or by 5. For the analysis, 10 volts at the output are assumed. Then, at the input of U8 (the output stage: U8 + Q8), the following voltages may be present: 10 V, 2 V, or 1 V.

(a) Range of 1 V: relays ON: RL1, RL2, and RL6.
1 V from R33-32 → U8 → Q8 → R (6.8 // 10 = 4 ohms) → Contacts (3,5 – RL6), (11,9 – RL2) → Terminal (H) <---> (HS) (3,5 – RL1), (9,11 – RL6) → −IN U8 (feedback loop).
“P.COM”, (12,14 – RL1), (L) <---> (LS), (11,9 – RL1), S.G.

(b) Range of 10 V: relays ON: RL7, RL1, RL2, and RL6.
10 V from R46 → U8, … Same path as 1 V.

(c) Range of 100 mV: relays ON: RL4, RL6, and RL7.
2 V from R32-34 → U8 → Q8 → R (6.8 // 10 = 4 ohms) → Contacts (3,5 – RL6), (3,4 – RL2), (8,6 – RL6), (6,8 – RL4), R37-36, (5,3 – RL4), (4,3 – RL1), and (11,9 – RL6) → −IN U8 (feedback loop).
From R38-37 (divide by 20: 0.1 V), (10,9 – RL2), (4,3 – RL3) → Terminal (H).
(HS) open.
(L), (9,10 – RL3), (12,13 – RL2) → S.G.
(LS) open.

(d) Range of 1 mA: relays ON: RL2, RL6, and RL7.
2 V from R32-34 → U8 → Q8 → R (6.8 // 10 = 4 ohms) → Contacts (3,5 – RL6), (11,9 – RL2), (4,3 – RL3) → Terminal (H) → R Load → Terminal (L) → (9,10 – RL3), (12,14 – RL2), (6,8 – RL6), (6,7 – RL4), (3,4 – RL5), (R35 + R36 + R37 + R38 = 2 kΩ) → S.G.
2 V at the top of R35 provides a 1 mA (2V / 2kOhms) path to the load resistor.
Feedback loop: top of R35 → (7,6 – RL5), (4,3 – RL4), (4,3 – RL1), (11,9 – RL6) → −IN U8.

