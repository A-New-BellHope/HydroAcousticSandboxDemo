# HydroAcousticSandbox Demo

A limited demo of the HydroAcoustic Sandbox, showcasing its capabilities for visualizing sound propagation in the ocean.

## Features

- Sound Speed Profile: Access HYCOM data for sound speed profiles over time.
- Ocean Floor Topography: Visualize the ocean floor using GEBCO data.
- Sound Propagation Simulation: Simulate how sound travels through different ocean locations.
- Visualization: Interactive visualizations for ray tracing sound.
- Bellhop output: Output to Bellhop format for further analysis.

## Installation

Before running the demo, ensure you have downloaded the necessary data files for GEBCO, HYCOM is downloaded automatically.

The demo is tested on the [GEBCO 2024 grid](https://www.bodc.ac.uk/data/open_download/gebco/gebco_2024/zip/), although any GEBCO grid should work as long as it is in the correct format.
After downloading the GEBCO data, unzip the file and place it anywhere convenient on the system.
The demo first looks for the GEBCO data in `C:\bellhop\GEBCO_2024_sub_ice_topo.nc`.
If the data are not found there, the demo will prompt the user to select the location of the GEBCO data file.

## Usage

The Hydroacoustic Sandbox includes a demo executable that can be run on Windows. Download the executable from the releases section, unzip and run `HydroAcousticSandbox.exe`.

After opening, select a region on the map and a date/time.
You may have to tell the demo where the GEBCO data file is located if it is not in the default location.
The demo will then visualize the ocean floor topography for the selected region.

## Viewing/Building from Source

Instruction for building on Windows using Unreal Engine 5.4:
1. Clone the repository:
   ```bash
   git clone https://github.com/A-New-BellHope/HydroAcousticSandboxDemo.git
   ```
2. Right click on the `HydroAcousticSandbox.uproject` file and select "Switch Unreal Engine version" to ensure it is set to Unreal Engine 5.4.
3. Right click on the `HydroAcousticSandbox.uproject` file and select "Generate Visual Studio project files".
4. Open the generated `.sln` file in Visual Studio.
5. Build the project in Visual Studio (Ctrl + Shift + B).
6. Run the project (F5) to launch the Unreal Engine editor.
7. In the Unreal Engine editor, open the `HydroBox` map to explore the demo.

## Data Sources

- HYCOM: [HYCOM Data](https://www.hycom.org/)
- GEBCO: [GEBCO Data](https://www.gebco.net/)

## License

Where applicable, the HydroAcoustic Sandbox is licensed under the MIT License. See the LICENSE file for more details.
