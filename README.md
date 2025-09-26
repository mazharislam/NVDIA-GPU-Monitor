# NVIDIA GPU Monitor for Jupyter Lab

Real-time NVIDIA GPU monitoring interface with interactive visualizations for Jupyter Lab environments.

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![CUDA](https://img.shields.io/badge/CUDA-11.0%2B-green)

## Features

- 🔍 Automatic NVIDIA GPU detection
- 📊 Real-time memory usage tracking
- 🌡️ Temperature and power monitoring  
- 📈 Interactive Plotly visualizations
- 🖥️ Integrated Gradio web interface
- 🔄 Auto-refreshing metrics (2-second intervals)
- 💾 Historical data tracking (last 100 data points)
- 🖱️ Start/stop/clear controls

## Requirements

- Python 3.8+
- NVIDIA GPU with CUDA support
- NVIDIA drivers installed
- Jupyter Lab or Jupyter Notebook

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/nvidia-gpu-monitor-jupyter.git
cd nvidia-gpu-monitor-jupyter

Install dependencies:

bashpip install -r requirements.txt

Launch Jupyter Lab:

bashjupyter lab

Open gpu_monitor.ipynb and run all cells

Usage
The notebook contains three main cells:

GPU Detection: Automatically detects and displays GPU specifications
Monitor Class: Initializes the monitoring backend
Gradio Interface: Launches the interactive dashboard

After running all cells, the interface provides:

Start/Stop monitoring controls
Real-time stats display
Memory usage plot
GPU utilization, temperature, and power plots

Compatibility
Tested on:

Windows 10/11 with NVIDIA GPUs
Ubuntu 20.04/22.04 with NVIDIA GPUs
macOS with eGPU (limited testing)

Supported GPUs:

All NVIDIA GPUs with CUDA compute capability 3.5+
Including: RTX 40/30/20 series, GTX 16/10 series, Quadro, Tesla, A100/A6000

Troubleshooting
No GPU detected:

Ensure NVIDIA drivers are installed: nvidia-smi
Verify CUDA installation: nvcc --version
Check PyTorch CUDA: python -c "import torch; print(torch.cuda.is_available())"

nvidia-smi not found:

Add NVIDIA to PATH: Usually in C:\Program Files\NVIDIA Corporation\NVSMI (Windows)
Linux: Install nvidia-utils package

Import errors:

Reinstall requirements: pip install -r requirements.txt --upgrade

Contributing
Contributions welcome! Please:

Fork the repository
Create a feature branch
Commit your changes
Push to the branch
Open a Pull Request

License
MIT License - see LICENSE file for details
Acknowledgments

NVIDIA for nvidia-smi and CUDA
Gradio team for the interface framework
PyTorch for CUDA bindings