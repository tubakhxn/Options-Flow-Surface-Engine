
# Options Flow Surface Engine

## Dev/Creator: tubakhxn


### What is this project about?
Options Flow Surface Engine is a Python tool for visualizing options exposure (gamma/vega) in 3D across strike prices and expiries. It generates synthetic (or real) options data, computes greeks, and produces interactive, publication-quality surface plots for quant research and analysis.

## Features
- Synthetic or real options data support
- Computes and visualizes gamma/vega surfaces
- 3D surface plot with color maps (plasma, viridis)
- Contour projections and animation
- Toggle between gamma and vega
- Interactive plot (plotly)
- Clean, publication-level quant visualization

## Requirements
- Python 3.8+
- numpy
- pandas
- matplotlib
- plotly


## How to Fork and Run
1. **Fork this repository** using the GitHub interface.
2. **Clone your fork** to your machine:
   ```bash
   git clone https://github.com/your-username/options-flow-surface-engine.git
   cd options-flow-surface-engine
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the project:**
   ```bash
   python main.py
   ```
   - Use `--help` for options (gamma/vega, backend, colormap, animation)

## Output
- Animated 3D surface plot of options exposure
- Interactive toggle for gamma/vega

---

---

This project is designed for research and visualization purposes. Replace synthetic data generation with real options data as needed.
