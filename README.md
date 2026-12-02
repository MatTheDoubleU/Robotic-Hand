# Glove-Controlled Robotic Hand

Low-cost, cable-driven robotic hand that mimics user's hand movements through glove with ensors. Designed it in SolidWorks, analyzed in Ansys, 3D printed .

![CAD assembly](cad1.png)

**Full write-up:** [robotic_hand_portfolio.pdf](robotic_hand_portfolio.pdf)

## Specs

- Each finger moves independently
- Each finger follows the glove proportionally
- Fully printable on a hobby FDM printer (Bambu Lab P1P)
- Off-the-shelf fasteners and Arduino electronics only
- Wireless glove-to-hand communication

## Hardware

| Item | Qty |
| --- | --- |
| Printed parts, PLA+ (3 unique parts) | 15 |
| Miuzei MS18 9 g servo | 5 |
| Arduino Uno and Arduino Mega | 1 each |
| Force-sensitive resistors (glove) | 5 |
| NRF24L01 radio module | 2 |
| M2 × 16 mm button-head screws | 14 |
| Fishing line (cables) | — |

## Status and next steps

- Servos verified driving the printed fingers; the glove worked with the cardboard prototype.
- Next: rebuild the glove electronics and connect them to the printed hand.

## Files

| File | What it is |
| --- | --- |
| [robotic_hand_portfolio.pdf](robotic_hand_portfolio.pdf) | Full design write-up |
| [decision_matrix.xlsx](decision_matrix.xlsx) | Concept selection matrix |
| [cad1.png](cad1.png), [cad2.png](cad2.png) | CAD renders |
