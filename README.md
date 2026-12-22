# Rocinante

![Rocinante, Nav and Tactical: sensor grid with 18 contacts, encounter forecast, 3D solar system map, contact list, velocity, acceleration and drive histories, sensor array and system log](assets/rocinante-desktop.png)

[Rocinante](https://logicencoder.com/rocinante/) is a browser command deck for a fictional corvette-class light frigate, made for people who enjoy science-fiction ship interfaces and want one they can operate. The deck has three sections, Nav & Tactical, Ship & Crew and Comms & Sensors, switched by tabs under the header. Every reading, crew member, contact and radio signal is generated in the browser by a small simulation; the page loads no real spacecraft or sensor data.

## Tech stack

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, Tailwind CSS, Lucide icons |
| 3D | Three.js for the solar system, the hull schematic with its deck cutaway, and the animated instrument scenes in the systems panels |
| Charts | Canvas plots for the telemetry histories, Recharts for the sensor array radar, SVG for the antenna and signal field |
| Simulation | A local step simulation that eases thrust, acceleration, drive temperature, shields, power shares and interference toward the active scenario |
| Delivery | Vite build served by a WordPress plugin through a shortcode |

## Nav and Tactical

The header shows a position pair, a clock, the ship's velocity and the reactor output, and the 3D solar system under it holds nine bodies from Mercury to Neptune, Ceres included, with moons, Saturn's rings and an asteroid belt. Drag rotates the map, right or Shift drag pans it, the wheel zooms, ROTATE and PAN set what a one-finger drag does, the zoom buttons step in and out, TOP looks straight down on the plane and RESET restores the view; a corner button opens the map in fullscreen. Eighteen generated contacts (ships, debris, stations, asteroids and unknowns) drift on the map and on the Sensor Grid, a radar with a 100,000 km range that colours each contact by threat level and counts the high threats.

Selecting a contact on the map, on the grid or in the Contact Analysis list makes it the active contact for the whole deck: Contact Analysis lists its type, distance, bearing, velocity and threat, and Contact Vector draws its bearing and range. Attitude & Course shows heading, pitch and roll, Navigation Instruments show reactor, fuel and velocity dials, and Velocity History plots velocity, acceleration and drive load over the last minute of simulated time.

## Encounter Forecast

Encounter Forecast projects the selected contact's motion relative to the ship as a straight line and marks the closest point of approach on a grid. Look-ahead is 60, 180 or 300 seconds and the safety radius is 2, 5 or 10 thousand km; both choices are remembered in the browser. The panel gives the closest approach, the time to it, the closing speed and the current range, and labels the contact INSIDE SAFETY, CAUTION (within twice the radius) or CLEAR. NEAREST CPA picks the contact that comes closest, and the panel opens in fullscreen.

<img src="assets/rocinante-encounter-forecast.png" width="420" alt="Encounter Forecast with 180 s look-ahead and 5k km safety radius, the ship marker, contact CNT-0006 with its closest point of approach, and closest approach, closing speed and range readouts marked CAUTION">

## Scenarios

The SIM menu in the header switches the whole ship between four scenarios: Cruise, High-G Burn, Emergency and Comms Interference. High-G Burn drives thrust to 98% and raises drive temperature, acceleration and crew G-load together; Emergency moves power toward weapons and shields, puts the crew on alert and holds the drive at 52% thrust; Comms Interference raises signal loss, which lowers channel signal and bandwidth and raises link latency. Values ease toward the new targets instead of jumping, fuel drops while the drive burns, and the System Log records the switch as INFO, WARNING (interference) or ALERT (emergency).

<img src="assets/rocinante-scenario-menu.png" width="420" alt="SIM scenario menu listing the Cruise, High-G Burn, Emergency and Comms Interference scenarios with a one-line description each">

## Ship and Crew

![Rocinante, Ship and Crew: propulsion, crew vitals and duty schedule, 3D hull schematic, shield sectors, power distribution, drive core, deck plan, weapons and life support](assets/rocinante-ship-and-crew.png)

The second section covers the vessel. Propulsion Systems shows main drive, RCS and fuel with the drive core temperature and remaining delta-v; Crew Vitals & G-Load, Crew Status and a three-watch Duty Schedule cover the four crew members; Weapons Status counts PDC turrets, missile tubes and the railgun; Life Support shows oxygen, pressure, cabin temperature and CO2. Shield Grid Status and the Shield Integrity Map track six shield sectors, and Epstein Drive Core and Vitals History plot core temperature and average heart rate. The Hull Schematic is a 3D model of the ship with hull, reactor, drive, shield, G-load, fuel and comms readouts; it rotates, pans and zooms like the solar map, opens in fullscreen, and its CUTAWAY mode clips the hull to show the decks inside.

Power Distribution splits the reactor output between weapons, shields, drive, life support and comms, always totalling 100%, and selecting a branch shows that system's readings. Deck Plan lists the four decks with the crew on each, and its INSPECT 3D CUTAWAY button opens the hull cutaway in fullscreen.

## Comms and Sensors

![Rocinante, Comms and Sensors: five radio channels, satellite uplink with latency plot, antenna array, spectrum panels, advanced sensors scope, sweep log and 3D signal field](assets/rocinante-comms-and-sensors.png)

The third section holds five radio channels: Fleet Comm, Emergency, Deep Space Net, MCRN Fleet and Distress Beacon, each with a frequency, a status and a signal bar. The selected channel sets the Satellite Uplink signal, latency and bandwidth across three relay satellites, and labels the Antenna Array and the 3D Signal Field. Both are wireframe views that turn by dragging and have zoom buttons and a reset; the Antenna Array also lists six antennas with their state.

EM Spectrum Analysis shows the normalised response from 20 MHz to 8 GHz. The Wideband Spectrum Analyzer switches between VHF, UHF and SHF, and a slider tunes its centre frequency. Sensor Sweep Log lists timed sweep entries.

## Advanced Sensors

Advanced Sensors plots the contact returns on a scope for the EM, Thermal or Grav band, as a scan or a waterfall. A confidence slider from 0 to 90% hides weaker returns, the panel shows return strength, SNR and noise with density, radiation, signal, range and G-load, clicking a return selects that contact for the whole deck, and ANALYZE jumps to Nav & Tactical with it selected. The band, view and confidence are remembered, and the diagnostics open in fullscreen.

## Layout and log

Every panel has a resize handle in its corner that also answers the arrow keys, and heights and column widths are remembered in the browser per desktop or mobile width, together with the last open section. Reset layout in the header restores the default sizes. On phones the panels stack in one column and the page scrolls. The System Log keeps the latest 24 timestamped INFO, WARNING and ALERT entries, from scenario changes to high-threat contacts and interference.

---

Private code: [roci-command-center](https://github.com/logicencoder/roci-command-center)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
