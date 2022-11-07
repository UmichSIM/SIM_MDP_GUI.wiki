The section describes how to setup environment for both frontend and backend development.

# Carla Installation
## System Requirements
+ Currently Only support Windows or Linux
+ Graphics card with at least `6GB` memory.

Referenced from [quickstart - carla](https://carla.readthedocs.io/en/latest/start_quickstart/).
## Packaged Version
Download pre-built packaged version from [this link](https://github.com/carla-simulator/carla/blob/master/Docs/download.md), download 
Import additional assets
Each release has it's own additional package of extra assets and maps. This additional package includes the maps Town06, Town07, and Town10. These are stored separately to reduce the size of the build, so they can only be imported after the main package has been installed.

1. [Download](https://github.com/carla-simulator/carla/blob/master/Docs/download.md) the appropriate package for your desired version of CARLA.

2. Extract the package:
   + On Linux:
   move the package to the Import folder and run the following script to extract the contents:'
   ```bash
   cd path/to/carla/root
   ./ImportAssets.sh
   ```
   + On Windows: Extract the contents directly in the root folder.

## Build from source
+ see [building carla from source](https://carla.readthedocs.io/en/latest/build_carla/) for general instruction
+ [docker scripts](https://github.com/UmichSIM/carla-docker-gui) for installing carla on ANY Linux distribution

# Frontend
TODO

# Backend
## Install Poetry
