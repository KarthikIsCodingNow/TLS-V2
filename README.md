# QuantumTree TLS (TLS-V2 / Porta-TLS)

Browser-based Terrestrial Laser Scanner (TLS) simulator and forestry telemetry suite. It estimates tree distance, total height, diameter at breast height (DBH), above-ground dry biomass (AGB), and CO2 sequestration using smartphone camera optics, device orientation sensors, client-side LiDAR point-cloud parsing, and multi-model fusion.

Live deployment: https://tls-umber.vercel.app

## Strengths & Core Capabilities

- **Clinometer & Camera HFOV Measurement (`src/engines/`, `src/calibration/`)**:
  - Computes horizontal distance ($D$) and total tree height ($H$) from observer eye height ($h_c$) and DeviceOrientation tilt angles ($\theta_{\text{base}}$, $\theta_{\text{top}}$), with manual distance override when IMU sensors are unavailable:
    $$D = \frac{h_c}{\tan(|\theta_{\text{base}}|)}, \qquad H = D \cdot (\tan(\theta_{\text{top}}) - \tan(\theta_{\text{base}}))$$
  - Estimates DBH from trunk pixel width across the camera frame and calibrated horizontal field of view ($\text{HFOV}$):
    $$\text{DBH} = 2 \cdot D \cdot \tan\left(\frac{w_{\text{trunk}}}{W_{\text{frame}}} \cdot \frac{\text{HFOV}}{2}\right)$$
  - Translates dimensions into biomass and CO2 offset using **Chave et al. (2014)** with regional species wood density ($\rho$):
    $$\text{AGB} = 0.0673 \cdot (\rho \cdot \text{DBH}^2 \cdot H)^{0.976}, \qquad \text{CO}_2 \approx \text{AGB} \times 1.835$$
- **Laser Scanner & Auto AI Trunk Tracker (`src/cv/`)**:
  - Supports both manual drag calipers on the live camera feed and automated trunk detection/tracking with shadow-occlusion handling.
- **Client-Side 3D Point Cloud Ingestion**:
  - Parses `.ply`, `.xyz`, `.csv`, and `.txt` LiDAR scan files directly in the browser, renders interactive 3D point clouds, and extracts trunk measurements without desktop GIS software.
- **Confidence, Consensus & Adaptive Forestry Intelligence (`src/confidence/`, `src/consensus/`)**:
  - Propagates angular and pixel measurement uncertainty into quality grades ([CONFIDENCE_ENGINE.md](CONFIDENCE_ENGINE.md)).
  - Rejects noisy multi-frame outliers via repeatability scoring ([CONSENSUS_ENGINE.md](CONSENSUS_ENGINE.md)) and compares multiple allometric biomass equations in the AFIE module ([AFIE.md](AFIE.md)).
- **135-Case Localized Benchmark Dataset (`src/data/`)**:
  - Ships a 135-tree synthetic benchmark dataset localized to Andhra Pradesh species (Neem, Banyan, Teak, Mango, Tamarind, etc.) with GPS coordinates, CSV export, and species biomass charts ([TESTING_CASES_SYNTHETIC_DATASET.md](TESTING_CASES_SYNTHETIC_DATASET.md)).

## Structure

```text
├── index.html           # Single-page shell and module views
├── app.js               # Application bootstrap
├── styles.css           # Flat-design dashboard and scanner styles
├── vite.config.js       # Vite + @vitejs/plugin-basic-ssl for local HTTPS sensor testing
└── src/
    ├── analytics/       # Species biomass & chart aggregation
    ├── calibration/     # Camera HFOV/VFOV & sensor calibration
    ├── confidence/      # Uncertainty propagation & quality grades
    ├── consensus/       # Multi-frame outlier rejection & repeatability
    ├── core/            # Config, logging, state, profiling
    ├── cv/              # Trunk extraction, edges, tracking, shadow handling
    ├── data/            # Synthetic benchmark dataset & species profiles
    ├── engines/         # DBH, fusion, and adaptive weighting engines
    └── ui/              # Dashboard, scanner, and registry controllers
```

## Running Locally

Camera access and `DeviceOrientation` events require `localhost` or HTTPS:

```bash
git clone https://github.com/KarthikIsCodingNow/TLS-V2.git
cd TLS-V2
npm install
npm run dev
```

`vite.config.js` enables `@vitejs/plugin-basic-ssl` on port `5173` (`--host`) so you can open the local network URL directly on a mobile phone for live camera and tilt testing.
