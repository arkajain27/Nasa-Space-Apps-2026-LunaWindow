# LunaWindow

**An interactive lunar landing-site analysis and mission-planning prototype built for the 2026 NASA Space Apps Challenge.**

LunaWindow is a Python-based web application that uses real astronomical data from NASA's Jet Propulsion Laboratory (JPL) Horizons system to compare solar illumination and direct-to-Earth geometric visibility at different locations on the Moon.

The goal is to help users explore how landing-site coordinates, mission timing, and elevation constraints affect potential lunar surface operations.

**[Live Application](https://nasa-space-apps-2026-lunawindow-kry4npdugv5kcjzvohpctc.streamlit.app/)** | **[NASA Space Apps Team Page](https://www.spaceappschallenge.org/2026/find-a-team/lunawindow1/)**

## The Problem

Choosing a location for a lunar surface mission involves more than identifying a suitable landing area. Mission planners must consider whether a location receives sunlight and whether Earth is geometrically visible for potential direct communication.

This is especially important near the lunar south pole, where the Sun can remain at low elevation angles and visibility conditions vary with location and time.

LunaWindow explores two questions:

- When are the Sun and Earth simultaneously above an idealized lunar horizon?
- How do those estimated visibility windows change between locations and under stricter elevation requirements?

## Features

### 1. NASA Ephemeris Integration

- Retrieves Sun and Earth positional data using NASA JPL Horizons.
- Supports custom lunar latitude and longitude coordinates.
- Allows users to specify a starting date, observation duration, and sampling interval.
- Processes timestamp, azimuth, and elevation data using Python.

### 2. Landing-Site Comparison

- Compares two lunar locations over the same observation period.
- Visualizes Sun and Earth elevation angles over time.
- Calculates the percentage of sampled observations when the Sun, Earth, or both are above the idealized horizon.
- Provides CSV exports of the retrieved data.

### 3. Mission Operations Analyzer

- Estimates intervals when the Sun and Earth are simultaneously above the idealized horizon.
- Uses linear interpolation between sampled elevation measurements.
- Calculates total estimated joint visibility time and the longest continuous window.
- Displays candidate windows in tables and an interactive timeline.
- Compares the two locations using the resulting visibility metric.

### 4. Interactive 3D Lunar Explorer

- Displays a rotatable, schematic 3D representation of the Moon.
- Marks the two selected locations using their latitude and longitude.
- Provides a spatial reference for comparing lunar locations.

*The 3D globe is illustrative and does not model actual lunar terrain.*

### 5. Local Horizon Sky Viewer

- Visualizes the Sun's and Earth's azimuth and elevation at selected observation times.
- Allows users to inspect individual sampled timestamps.
- Displays mission-status indicators for solar elevation, Earth elevation, and simultaneous geometric visibility.

### 6. Landing Window Robustness Analysis

- Lets users adjust minimum Sun and Earth elevation requirements.
- Recalculates estimated visibility durations under those constraints.
- Compares ideal and margin-adjusted visibility windows.
- Shows how increasingly restrictive clearance requirements affect each location.

### 7. Engineering Sensitivity Experiments

Runs four predefined scenarios:

- Baseline: no additional elevation margin.
- Solar constraint: 0.5° minimum Sun elevation.
- Communication constraint: 0.5° minimum Earth elevation.
- Combined constraint: 0.5° minimum for both.

Results are presented through comparison tables, interactive graphs, and downloadable CSV files.

## How It Works

LunaWindow follows a straightforward analysis pipeline.

**Step 1 — User inputs**

Users specify two lunar coordinates, a UTC starting date, a duration of 1–3 days, and a sampling interval of 1, 2, 3, or 6 hours.

**Step 2 — NASA data retrieval**

The application queries JPL Horizons through Astroquery for the Sun and Earth as observed from each specified lunar location.

**Step 3 — Data processing**

The returned timestamps and angular coordinates are organized into Pandas DataFrames.

For the baseline analysis, a celestial body is considered geometrically visible when its elevation angle is greater than 0° relative to the idealized horizon.

**Step 4 — Visibility-window estimation**

The application estimates simultaneous Sun/Earth visibility periods through linear interpolation between consecutive observations.

**Step 5 — Engineering analysis**

Users compare the two locations, adjust minimum elevation requirements, explore sensitivity scenarios, and export results.

These calculations provide exploratory geometric estimates rather than validated mission-operational predictions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic and numerical calculations |
| Streamlit | Interactive web interface |
| NASA JPL Horizons | Astronomical ephemeris data |
| Astroquery | Programmatic Horizons queries |
| Astropy | Astronomical time conversion |
| NumPy | Numerical operations |
| Pandas | Data processing and analysis |
| Plotly | Interactive graphs and 3D visualization |
| GitHub | Source-code hosting |
| Streamlit Community Cloud | Public application deployment |

## Running Locally

Clone the repository:

```bash
git clone https://github.com/arkajain27/Nasa-Space-Apps-2026-LunaWindow.git
cd Nasa-Space-Apps-2026-LunaWindow
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch the application:

```bash
python -m streamlit run app.py
```

Streamlit will provide a local browser address for the application.

An active internet connection is required to retrieve data from NASA JPL Horizons. The availability of the public deployment and remote ephemeris service may vary.

## Scientific Limitations

LunaWindow is an educational and exploratory engineering prototype. It is not a flight-certified lunar mission-planning system.

The current implementation has several important limitations:

- **Idealized horizon:** Local topographic obstruction by crater rims, mountains, and other lunar terrain is not modeled.
- **Approximate visibility windows:** Window durations are estimated using linear interpolation between discrete observations. They are not exact rise or set times.
- **Sampling dependence:** Results can vary with the selected sampling interval.
- **No power-generation model:** Solar-panel orientation, efficiency, battery capacity, and spacecraft power consumption are not modeled.
- **No communication link budget:** Geometric Earth visibility does not guarantee an operational communication link.
- **No eclipse analysis:** Eclipse and shadowing effects beyond the simplified elevation calculation are not independently modeled.
- **Schematic lunar globe:** The visualization does not use a real lunar elevation model.
- **Limited decision metric:** A location with more simultaneous Sun/Earth visibility is not necessarily a safer or better landing site overall.

Future work could include lunar topographic data, numerical convergence testing, terrain-aware horizon modeling, and detailed power and communication simulations.

## NASA Data and References

**Primary data source:**

[NASA Jet Propulsion Laboratory — Horizons System](https://ssd.jpl.nasa.gov/horizons/)

LunaWindow retrieves solar and Earth ephemerides for user-selected locations on the Moon.

**Supporting documentation:**

- [Astroquery JPL Horizons Documentation](https://docs.astropy.org/projects/astroquery/en/stable/jplhorizons/jplhorizons.html)
- [Astropy Documentation](https://docs.astropy.org/en/stable/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Plotly Python Documentation](https://plotly.com/python/)

## AI Assistance Disclosure

ChatGPT was used during development to assist with brainstorming, technical research, debugging, visualization design, and documentation.

AI assistance contributed to the application's implementation and presentation materials.

LunaWindow does not integrate a generative AI model into its runtime calculations. Astronomical observations are retrieved from NASA JPL Horizons, while visibility and sensitivity estimates are calculated by the application's Python code.

The 3D lunar globe is a schematic visualization and should not be interpreted as measured lunar topography.

## Project Background

LunaWindow was independently developed by **Arka Jain** as a solo submission to the **2026 NASA Space Apps Challenge**, under the *Lunar Landing Site Navigator* challenge.

The project was completed and submitted in November 2026.

Its primary purpose is to demonstrate how publicly available astronomical data, numerical methods, and interactive software can be combined to explore practical constraints relevant to lunar surface missions.

## Project Links

- **Live Demo:** https://nasa-space-apps-2026-lunawindow-kry4npdugv5kcjzvohpctc.streamlit.app/
- **GitHub Repository:** https://github.com/arkajain27/Nasa-Space-Apps-2026-LunaWindow
- **NASA Space Apps Team:** https://www.spaceappschallenge.org/2026/find-a-team/lunawindow1/

---

*LunaWindow is an independent educational project and is not an official NASA mission-planning application.*
