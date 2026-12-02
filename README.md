# Glove-Controlled Robotic Hand

A low-cost, cable-driven robotic hand that copies your hand's motion through a sensor glove. I designed it in SolidWorks, analyzed the joints by hand and in Ansys, and 3D printed and assembled it.

![CAD assembly](cad1.png)

**Full write-up:** [robotic_hand_portfolio.pdf](robotic_hand_portfolio.pdf)

## Specs

- Each finger moves independently
- Each finger follows the glove proportionally
- Fully printable on a hobby FDM printer (Bambu Lab P1P)
- Off-the-shelf fasteners and Arduino electronics only
- Wireless glove-to-hand communication

## Design process

1. **Concepts:** compared cable drive (one servo per finger pulling an antagonistic cable pair) against direct drive (a servo at every joint).
2. **Proof of concept:** a cardboard prototype with an FSR glove showed independent finger control before any CAD.
3. **Selection:** a weighted decision matrix (mass, cost, part count, dexterity) picked cable drive, 9.04 to 5.37. See [decision_matrix.xlsx](decision_matrix.xlsx).
4. **CAD:** SolidWorks model with M2 pin joints, palm-mounted servos, cable guides, and only 3 unique printed parts.
5. **Analysis:**
   - Max cable tension from servo stall torque: about 17.7 N
   - Clevis bearing stress at the pin: about 1.1 MPa (tongue and prongs balanced)
   - Pin double shear: about 4.4 MPa
   - Ansys FEA: 1.95 MPa peak at the hole edge, mesh converged within 2%, safety factor about 15
6. **Build:** printed in PLA+ (2 walls, 10% infill), segments oriented so the pin load runs along the layers.
7. **Iteration:** clearance holes fit as modeled, but thread-forming holes at the 1.6 mm tap-drill size stripped the screws. The next revision sizes those holes with a printed test coupon.

## Hardware

| Item | Qty |
| --- | --- |
| Printed parts, PLA+ (3 unique designs) | 15 |
| Miuzei MS18 9 g servo | 5 |
| Arduino Uno and Arduino Mega | 1 each |
| Force-sensitive resistors (glove) | 5 |
| NRF24L01 radio module | 2 |
| M2 × 16 mm button-head screws | 14 |
| Fishing line (cables) | — |

## Status and next steps

- Servos verified driving the printed fingers; the glove worked with the cardboard prototype.
- Next: rebuild the glove electronics and connect them to the printed hand.
- Then: analyze the cable anchor at the fingertip, size thread-forming holes with a coupon, and upgrade servos for grip force.

## Files

| File | What it is |
| --- | --- |
| [robotic_hand_portfolio.pdf](robotic_hand_portfolio.pdf) | Full design write-up |
| [decision_matrix.xlsx](decision_matrix.xlsx) | Concept selection matrix |
| [cad1.png](cad1.png), [cad2.png](cad2.png) | CAD renders |
