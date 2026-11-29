# Data

The C-MAPSS turbofan engine degradation data is **not** committed to this repository. Download it and place the files in this folder:

- `train_FD001.txt` ... `train_FD004.txt`
- `test_FD001.txt` ... `test_FD004.txt`
- `RUL_FD001.txt` ... `RUL_FD004.txt`

Sources:

- NASA Prognostics Center of Excellence, Turbofan Engine Degradation Simulation Data Set:
  https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/
- NASA Open Data Portal:
  https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data

Each file is whitespace-separated with 26 columns: engine id, cycle, 3 operational settings, 21 sensor readings. See the notebook for how they are loaded and what each subset contains.
