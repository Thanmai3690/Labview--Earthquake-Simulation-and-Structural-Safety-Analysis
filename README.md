# Earthquake Simulation and Structural Safety Analysis System

A LabVIEW-based simulation and structural analysis tool designed to model building dynamics under seismic loads, solve structural response using the Newmark-Beta numerical integration method, evaluate structural safety thresholds, and export simulation data.

## Project Structure

```text
Labview_project/
├── Earthquake_Main Folder/
│   ├── Earthquake_Main.vi              # Main user interface and execution controller
│   ├── Building_Model.vi               # Structural parameters and dynamic building modeling
│   ├── Earthquake_Simulation.vi        # Seismic waveform generation and simulation engine
│   ├── Newmark_Beta_Solver_Simple.vi   # Numerical integration solver for structural response
│   ├── Safety_Analysis.vi              # Structural safety evaluation and threshold checks
│   └── Results_Export.vi               # Data logging and CSV export utility
├── Earthquake_Results.csv              # Sample output dataset from simulation runs
└── Group5_Report.pdf                   # Detailed project documentation, methodology, and findings
