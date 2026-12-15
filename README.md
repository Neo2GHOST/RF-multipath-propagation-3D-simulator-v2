# RF Multipath Propagation 3D Simulator v2 — a bigger city and a physics-based radio model

The **extended version** of the [RF Multipath Propagation 3D Simulator](https://github.com/Neo2GHOST/RF-multipath-propagation-3D-simulator).
A **stationary transmitter (TX) on a lattice mast** sends to a **receiver (RX) in a car** that drives through a city.
For every frame the simulator draws the radio paths from TX to the car antenna and calculates the
received signal: direct path, ground and wall reflections, edge diffraction, double diffraction, their combinations and
diffuse scattering. Each kind of path has its own colour and its own known equation, and the strongest path
of every frame is drawn as a moving dashed line. The car also drives down into an **underground car park**.

### ▶ [Run the simulator in your browser](https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator-v2/)

Made, in simplified form, as a teaching aid for my students of **Radio Electronics** and **Radio Technology**
at VŠB – Technical University of Ostrava.

![The car with the receiving antenna: coloured radio paths of every propagation type, legend at the bottom left, live graphs on the right](docs/images/screenshot-car-paths.jpg)

<sub>The car with the receiving antenna in the middle street. Green lines are wall reflections, red edge diffraction,
orange double diffraction, violet diffraction followed by a reflection, thin yellow lines diffuse scattering. The legend
at the bottom left shows the equation used for each type, the number of paths and the strongest level.</sub>

## What is new in v2

| | Original version | v2 |
|---|---|---|
| City | one L-shaped street, a few houses | 52 houses of varied shapes and heights, a ring street, a 205 m long middle street, an underpass under a house, trees, street lamps, sidewalks |
| Big reflectors | one building | two large faceted buildings with flat walls: a leaning hall with wings in the south and a concave crescent in the west |
| Car route | a short drive | 1081 m (148 s loop): the whole middle street, a spin on the spot, the whole ring street, a detour through an underground car park and on to a garage at the east end of the middle street |
| Underground | — | a car park under two houses: 0.6 m concrete ceiling with lawn on top, 20 % ramp, 5 m of soil around it; the obstacles between the camera and the car fade out while the car is underground |
| Paths | direct, reflections, one knife edge | 8 path types: direct, ground reflection, reflections up to 5th order, double diffraction, reflection + diffraction combinations, diffuse scattering |
| Dominant path | — | the strongest single path of every frame is drawn as a moving dashed line and marked in the table |
| Radio model | fixed | 6 levels of detail, choice of equations, frequency 100 MHz – 2.4 GHz, polarisation V / H |
| Colours | not tied to the path type | one colour per propagation type, the same in the 3D scene, legend, table and graphs |

## Path types, colours and equations

| Colour | Path type | Equation / model |
|---|---|---|
| 🔵 blue | Direct path (LOS) | Friis; through buildings: linear dB/m or COST-231 multi-wall with ITU-R P.2040 slab loss; through soil and floors: ITU-R P.2040 slab loss |
| 🩵 cyan | Ground reflection | Fresnel reflection coefficient (TE/TM), ground permittivity from ITU-R P.2040 |
| 🟢 green | Reflections from buildings (order 1–5) | image method, Fresnel TE/TM, ITU-R P.2040 materials (concrete, brick, glass, metal…), Ament roughness |
| 🔴 red | Diffraction on an edge | knife-edge (ITU-R P.526) or UTD wedge (Kouyoumjian–Pathak with Luebbers coefficients) |
| 🟠 orange | Double diffraction | Epstein–Peterson, Deygout or UTD cascade |
| 🩷 pink | Reflection → diffraction | Fresnel × UTD |
| 🟣 violet | Diffraction → reflection | UTD × Fresnel |
| 🟡 yellow | Diffuse scattering | Effective Roughness model (Lambertian or directive, scattering coefficient S) on 4 × 4 m wall tiles |

Paths are **summed coherently** (complex phasors, so you see the fading) or as **power**; diffuse scattering is always
added as power. Vegetation loss follows ITU-R P.833. For comparison the panel also shows the empirical models
**free space, plane earth, Okumura–Hata and COST-231 Hata**.

### Levels of detail

| Level | Model |
|---|---|
| 1 | free space (Friis) |
| 2 | two-ray model (+ ground reflection) |
| 3 | reflections from buildings (Fresnel) |
| 4 | reflections + knife-edge diffraction |
| 5 | UTD, double diffraction, combinations, roughness |
| 6 | full model (+ scattering, vegetation, walls) — the default at start |

Every mechanism can also be switched on and off separately (custom level).
The transmitter has 30 dBm, the antenna is 40 m above the ground.
The geometry of the paths is precomputed; the levels are calculated live from the equations, so a change of frequency,
polarisation or model shows at once.

![Overview: the transmitter mast with all the paths to the car, the city with the ring street and the graphs in the side panel](docs/images/screenshot-city-overview.jpg)

<sub>An overview during the intro: all paths from the transmitter mast to the car. On the right the phase of each path,
their sum at the antenna, the RSSI history (fading) and the path delays.</sub>

## The underground car park

In the middle of the middle street the car turns north (towards the transmitter), drives down a ramp into a car park
under two houses, goes round it and drives back up. Under ground the signal arrives in three ways:

- **through the 0.6 m concrete ceiling** (the direct path): at 100 MHz it loses only 10–17 dB, at 2.4 GHz several tens of dB;
- **by diffraction** over the edges of the ramp near the entrance;
- **by reflections**: an octagonal concrete tower stands right opposite the entrance; its facade mirrors the
  transmitter down the ramp, and reflections from the floor and the ceiling (order 2–5) carry the signal into the hall.

At 100 MHz the direct path through the ceiling is the strongest; at 2.4 GHz the reflections win. While the car is
under ground, the buildings, the ceiling and the terrain between the camera and the car fade out, so the car and its
paths stay visible.

![The car in the underground car park seen through the house above it: reflections (green), reflection + diffraction (pink) and the dashed dominant direct path through the ceiling](docs/images/screenshot-underground.jpg)

<sub>The car in the underground car park. The house and the ceiling above it fade out. Green: reflections that came in
through the ramp, pink: reflection + diffraction, dashed blue: the dominant path of this frame (direct path through
the ceiling).</sub>

## What you can see

- **The 3D city** with the transmitter mast, buildings, trees and the car on its route.
- **Every radio path in 3D**, coloured by its type; line width and opacity follow the received level.
  The **dominant path** of the frame is a moving dashed line.
- **Legend of propagation types** (bottom left): click a row to switch the type on or off, hover to highlight it.
- **Live graphs** (Czech and English labels): phase shift of the delayed signals, their sum at the antenna,
  RSSI history, time delays of the paths and the sum of the delayed signals.
- **Table of paths and levels** with the type, length, extra loss over free space and RSSI of every path, and the total.
- **Click any object** to see its name and position.

## How to run it

**Online:** open **https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator-v2/** (the 17 MB page takes a few seconds to load).

**Offline:** no installation is needed. **Download [`RF-multipath-propagation-v2.html`](RF-multipath-propagation-v2.html)**
(about 17 MB; the 3D scene, the precomputed paths and the [three.js](https://threejs.org) library are embedded) and open it in a
current web browser (Chrome, Edge or Firefox). It works offline. A computer with a graphics card is recommended.

The simulation starts with an **intro**: a camera flight over the city while the side panel scrolls through all the
settings and graphs. When the intro ends, the car is on the middle street just before the underground car park; then
the scene runs in a loop and the camera is yours.

### Controls

| Key / mouse | Action |
|---|---|
| Mouse drag | look around |
| Mouse wheel | zoom |
| `W` `A` `S` `D` | move through the scene |
| `E` / `Q` | up / down |
| `Shift` | move faster |
| `Space` | pause (the camera stays free) |
| `←` / `→` | step frame by frame (`Shift` = ±10 frames) |
| Click | information about the object |
| `R` | reset the camera |
| `C` | show / hide the radio paths |
| `T` | show / hide the indirect paths |
| `L` | show / hide the legend of propagation types |
| `G` | grid |
| `S` | side panel |
| `H` | help |

## Ideas for students

- Go through levels 1 → 6 and watch how the RSSI history changes. Which mechanism adds the most?
- Switch from 100 MHz to 2.4 GHz. Why does the diffraction behind buildings become much weaker?
- Compare knife-edge and UTD diffraction, or Epstein–Peterson and Deygout, at the same place.
- Compare the coherent and the power sum: where do the deep fades come from?
- Follow the car into the underground car park. Which path is dominant at 100 MHz and which at 2.4 GHz, and why?
- Set the maximum reflection order to 1, 3 and 5 in the car park. How far into the hall do the reflections reach?
- Follow the car into the garage with 1 m thick concrete walls at the east end and watch the direct path.
- Compare the simulated level with Okumura–Hata and COST-231 Hata. Why do they differ here?

## Limitations

The model is simplified for teaching and it is not a planning tool. Windows and small details are ignored for the
radio model, the polarisation is not rotated after a reflection, only the strongest scattering tiles are drawn (all of
them are summed), and the empirical models are mostly used outside their range of validity (short distances, low antenna).

## Pro studenty (česky)

Rozšířená verze 3D simulátoru vícecestného šíření. Větší město (52 domů, okružní a střední ulice, podjezd,
dvě velké odrazné budovy, stromy, podzemní garáže) a auto, které ujede 1081 m. Každý typ šíření má svou barvu
a svou rovnici: přímá trasa (Friis), odraz od země a od budov až do 5. řádu (Fresnel, ITU-R P.2040), ohyb na hraně
(knife-edge ITU-R P.526 nebo UTD), dvojitý ohyb (Epstein–Peterson, Deygout, UTD), kombinace odrazu a ohybu a difúzní
rozptyl. Nejsilnější trasa každého snímku se kreslí přerušovanou čarou. V podzemních garážích přichází signál přes
betonový strop, ohybem přes hrany rampy a odrazy od domu naproti vjezdu; překážky nad autem se přitom zprůhlední.
Model má 6 úrovní detailu, volbu kmitočtu 100 MHz – 2,4 GHz a polarizace. Stačí stáhnout soubor `RF-multipath-propagation-v2.html` a otevřít ho
v prohlížeči, nic se neinstaluje, nebo ho spustit rovnou online: https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator-v2/

## Author

Created by **Martin Tomis** + AI
Katedra telekomunikační techniky (Department of Telecommunications), FEI, VŠB – Technical University of Ostrava

## License

[MIT](LICENSE). The embedded [three.js](https://threejs.org) library is under its own MIT license.
