# QuantumTree TLS (TLS-V2 / Porta-TLS)

Browser-based Terrestrial Laser Scanner (TLS) simulator and forestry measurement suite. It estimates tree distance, total height, diameter at breast height (DBH), above-ground dry biomass (AGB), and CO2 offset using smartphone camera optics, device orientation sensors, client-side LiDAR point-cloud parsing, and multi-model fusion.

Live deployment: https://tls-umber.vercel.app

## Core Measurement Models

- **Clinometer Distance & Height**: Uses observer eye height ($h_c$) and base/top tilt angles ($\theta_{\text{base}}$, $\theta_{\text{top}}$) from DeviceOrientation sensors (with manual distance override):
  $$D = \frac{h_c}{\tan(|\theta_{\text{base}}|)}, \qquad H = D \cdot (\tan(\theta_{\text{top}}) - \tan(\theta_{\text{base}}))$$
- **Trunk DBH from Camera HFOV**: Computes diameter at breast height from pixel trunk width across the frame and calibrated horizontal field of view ($\text{HFOV}$):
  $$\text{DBH} = 2 \cdot D \cdot \tan\left(\frac{w_{\text{trunk}}}{W_{\text{frame}}} \cdot \frac{\text{HFOV}}{2}\right)$$
- **Biomass & CO2 (Chave et al., 2014)**: Combines species wood density ($\rho$), $\text{DBH}$, and $H$:
  $$\text{AGB} = 0.0673 \cdot (\rho \cdot \text{DBH}^2 \cdot H)^{0.976}, \qquad \text{CO}_2 \approx \text{AGB} \times 1.835$$

## Modules & Capabilities

- **Telemetry Dashboard**: Aggregated tree counts, total dry biomass, CO2 equivalents, species breakdown charts, and recent registry entries.
- **Laser Scanner & Auto AI Tracker**: Manual drag calipers and automated trunk tracking with live pitch/range readouts.
- **Point Cloud Ingestion**: Imports `.ply`, `.xyz`, `.csv`, and `.txt` LiDAR scan files directly in the browser and renders interactive 3D point clouds.
- **Calibration, Confidence & Consensus Engines (`src/`)**: Propagates angular/pixel error bounds, rejects multi-frame outliers, and computes measurement reliability scores (documented in [CONFIDENCE_ENGINE.md](CONFIDENCE_ENGINE.md), [CONSENSUS_ENGINE.md](CONSENSUS_ENGINE.md), [AMSFE.md](AMSFE.md), and [AFIE.md](AFIE.md)).
- **Localized Benchmark Dataset**: 135-tree synthetic dataset covering regional Andhra Pradesh species (`src/data/syntheticBenchmarkDataset.js`, documented in [TESTING_CASES_SYNTHETIC_DATASET.md](TESTING_CASES_SYNTHETIC_DATASET.md)).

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

`vite.config.js` enables `@vitejs/plugin-basic-ssl` on port `5173` (`--host`) so you can test directly from a mobile phone on the same Wi-Fi network.
