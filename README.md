# Written by: Vincent Wallace
# CesiumJS Final Part 1
# Interactive Satellite Contact Planner
# Virginia Tech – AOE 5984 Computer-Aided Space Mission Analysis

# Project Summary
The Interactive Satellite Contact Planner is a CesiumJS application that visualizes spacecraft in different orbital regimes and evaluates their geometric visibility and communication capabilities with a network of ground stations. This application is an extension of the NASA LEO Spacecraft Contact Planner originally developed for a Computer-Aided Space Mission Analysis course at Virginia Tech. The original application was limited to three spacecraft in LEO and one theoretical ground station at Virginia Tech. The user can now search for spacecraft from a local database, obtain corresponding 3D models automatically, and evaluate contact opportunities and maximum achievable bitrates with 19 ground stations. The purpose of this application is to allow the user to evaluate the effects of orbital characteristics, ground station locations, and communication parameters on spacecraft connectivity without having to perform these calculations individually.

# Project Narrative
## Overview
The three spacecraft initially displayed are the ISS, NASA Swift Observatory, and NASA Terra. Additional spacecraft can be added or removed using the upper-left panel. The default simulation covers a 24-hour period starting on October 23, 2026 at 12:00:00 UTC and runs at 10 times real time. Dashed teal lines connect each spacecraft to its closest visible ground station. Clicking a spacecraft displays its orbital data, contact statistics, and current communication link information.

## Project Goal
One of the main results from the original application was that the NASA Swift Observatory had no contact opportunities with the Virginia Tech ground station. This demonstrated how the location of a ground station, along with the inclination and altitude of a spacecraft, can affect its geometric visibility. One of the main goals of this application was to expand upon this analysis by incorporating a global network of ground stations and evaluating how much data could potentially be transmitted per second during a contact opportunity.

## Development
Rather than extracting orbital elements from individual TLE.txt files, the application now obtains orbital elements from active.json, a local catalog derived from CelesTrak and obtained through Satvisor [1,2]. The searchOrbitalData() function searches this catalog by spacecraft name or NORAD ID. Live CelesTrak retrieval was initially implemented but was removed to reduce code complexity and avoid relying on the availability of CelesTrak during the simulation. The original NASA spacecraft models are still locally stored [3-5], although additional models can now be obtained from Satvis [6]. The findModel() function checks for a local model before searching the Satvis model manifest by NORAD ID. The modelAvailable() function checks the GLB header and file length. If a corresponding model can't be obtained, a generic NASA CubeSat model is used instead [7], followed by a colored point if that model is also unavailable. The original Virginia Tech ground station was replaced by 19 approximate KSAT ground station locations [8]. Communication link calculations were also incorporated to determine the maximum achievable bitrate between a spacecraft and its closest visible ground station. The elevation mask, communication parameters, and simulation starting date and time can now be changed by the user. Collapsible menus were also introduced to prevent the control panel from taking up too much of the application window.

## Result
The application is no longer limited to three predetermined spacecraft. During development, Landsat 9 was successfully added to the simulation, and its shared spacecraft model was retrieved from Satvis. The application also calculates the total amount of time that a spacecraft is visible to at least one ground station, rather than evaluating contact times with only one station. The selected ground station changes as the spacecraft moves, and its maximum achievable bitrate is updated throughout the simulation. It should be noted that these results are theoretical approximations based on two-body orbital propagation and idealized communication parameters, rather than actual scheduled communication opportunities.

## Next Steps
One future improvement would be replacing the two-body Keplerian orbital model with SGP4 to obtain more accurate orbital trajectories. Another potential improvement would be assigning different communication parameters to individual spacecraft and ground stations. Ground sample distance (GSD) calculations, camera footprint visualization, and onboard image processing could also be incorporated to evaluate the relationship between image acquisition, onboard processing, and data transmission.

# Architecture
The application consists of an HTML file containing JavaScript and CSS, a local orbital database, and a folder containing spacecraft models. CesiumJS is used to visualize the spacecraft, trajectories, ground stations, and communication links. Figure 1 illustrates the architecture of the application.

![Application architecture](Figures/architecture.png)

Figure 1. Architecture of the Interactive Satellite Contact Planner.

## Orbital Propagation
The prepareOrbit() function approximates the semi-major axis from mean motion and adjusts mean anomaly to correspond to the starting simulation time. The orbital period is calculated from the semi-major axis using Kepler's third law. The solveKepler() function uses Newton-Raphson iteration to calculate eccentric anomaly from Kepler's equation. The KeplerToECI() function then calculates the ECI-components of the spacecraft position. These are transformed into ECEF-components using eciToCesium() and the sidereal angle calculated from getSiderealAngle(). Positions are stored in 60 second intervals using Cesium.SampledPositionProperty(), and fifth-degree Lagrange polynomial interpolation produces smooth spacecraft movement. Epoch warnings indicate when the simulation time is far from the orbital epoch.

## Ground Station and Communication Analysis
The satElevationAndRange() function uses satellite.js [9] to calculate slant range and elevation from the spacecraft position and ground station coordinates. The bestStation() function selects the station with the shortest slant range that satisfies the elevation mask. The contacts() function evaluates visibility every 30 seconds and uses linear interpolation to approximate contact window boundaries. Overlapping contacts are not counted twice. The computeMaxBitrate() function calculates the wavelength from the carrier frequency and uses the free-space path loss equation, transmit power, antenna gains, and other losses to calculate received signal power. The receiver noise power is calculated from the noise spectral density and bandwidth. The ratio of received signal power to receiver noise power is then used in Shannon's capacity equation to calculate the maximum achievable bitrate. The transmitter line loss and atmospheric loss are assumed to be -1 dB and 0 dB, respectively. Gains and losses are converted to linear coefficients, and the bitrate is rounded down to the nearest whole bit per second. The updateLinks() function updates the selected ground station and bitrate on each clock tick. If no station satisfies the elevation requirement, the bitrate is zero. The user-defined communication parameters apply to all loaded spacecraft and are not necessarily their actual radio specifications.

## CesiumJS Features
Time dynamic data is demonstrated through spacecraft animation and communication links, geospatial analysis through contact and slant range calculations, and advanced camera control through tracking, zoomTo(), flyTo(), and lookAt() [10,11]. Asynchronous functions and try/catch statements are used to handle unavailable orbital data and model resources.

# Supporting Documents
## Usage
Store final-part-1.html and active.json in the same project directory, along with the Models folder containing the ISS, Swift, Terra, and generic GLB files. Enter a valid Cesium ion access token in the HTML. From the project directory, start a local server:

python -m http.server 8000

Open http://localhost:8000/final-part-1.html. Use the upper-left panel to add spacecraft, adjust simulation and communication parameters, and control the camera. Select a spacecraft to view its orbital and communication information.

## Application Demonstration
A working demonstration of the Interactive Satellite Contact Planner is publicly available through GitHub Pages and can be accessed using the following link:

[Interactive Satellite Contact Planner](https://vincentxwallace.github.io/cesium-final-part-1/final-part-1.html)

## Supporting Visuals

![Overall application interface](Figures/overview.png)

Figure 2. Overall application interface and KSAT ground station network.

![Landsat 9 spacecraft](Figures/landsat9.png)

Figure 3. Landsat 9 with its automatically retrieved spacecraft model.

![Active communication link](Figures/communication.png)

Figure 4. Active communication link between NASA Terra and the KSAT ground station in Singapore, along with the maximum achievable bitrate.

![Different orbital regimes](Figures/orbital_regimes.png)

Figure 5. Orbital trajectories of the ISS (LEO), NAVSTAR 43 (MEO), and GOES 16 (GEO).

# References
[1] CelesTrak. (n.d.). General perturbations orbital data. https://celestrak.org/NORAD/elements/
[2] Satvisor. (n.d.). Satvisor data repository, active satellite catalog [JSON data]. https://github.com/satvisorcom/satvisor-data — local snapshot used in this application contains orbital epochs from October 2026. Catalog file: https://raw.githubusercontent.com/satvisorcom/satvisor-data/master/celestrak/json/active.json
[3] National Aeronautics and Space Administration. (n.d.). Swift [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/swift/
[4] National Aeronautics and Space Administration. (n.d.). International Space Station (ISS) (B) [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/international-space-station-iss-b/
[5] National Aeronautics and Space Administration. (n.d.). Terra [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/terra/
[6] Flowm and contributors. (n.d.). Satvis 3D models [Model repository]. https://github.com/Flowm/satvis-3d-models — individual model authors and licenses are recorded in the repository manifest.
[7] National Aeronautics and Space Administration. (n.d.). CubeSat 2 RU Generic [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/cubesat-2-ru-generic/
[8] Kongsberg Satellite Services. (n.d.). The KSAT global ground station network. https://www.ksat.no/ground-network-services/the-ksat-global-ground-station-network/
[9] satellite.js contributors. (n.d.). satellite.js [JavaScript library, version 5.0.0]. https://github.com/shashwatak/satellite-js
[10] Cesium. (n.d.). Build a flight tracker [CesiumJS tutorial]. https://cesium.com/learn/cesiumjs-learn/cesiumjs-flight-tracker/
[11] Cesium. (2024, August 1). Becoming a Cesium Certified Developer. https://cesium.com/blog/2024/08/01/becoming-a-cesium-certified-developer/
