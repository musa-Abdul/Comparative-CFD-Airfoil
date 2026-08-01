# Day 1 — Setting Up OpenFOAM Aerodynamic Simulation Workflow

## Objective

The objective of Day 1 was to prepare my OpenFOAM environment, select a suitable aerodynamic tutorial case, and understand the structure of an OpenFOAM CFD simulation before performing any modifications or running my own analysis.

---

## OpenFOAM Environment Verification

I started by entering my Ubuntu OpenFOAM environment through Multipass and verified that OpenFOAM was correctly installed.

OpenFOAM version:

OpenFOAM-13

I also confirmed the location of the OpenFOAM tutorials:

/opt/openfoam13/tutorials

---

## Selecting the First CFD Tutorial Case

After exploring the available OpenFOAM tutorial cases, I selected the `airFoil2D` case as my first aerodynamic simulation example.

The case was selected because it provides an introduction to aerodynamic flow analysis and connects with my future objective of comparing airflow behaviour around a flat plate and a NACA 0012 airfoil.

---

## Creating CFD Workspace

I created a dedicated CFD workspace for organizing my simulation cases.

Workspace location:

/home/ubuntu/CFD_projects

The OpenFOAM tutorial case was copied into this directory:

/home/ubuntu/CFD_projects/airFoil2D

---

## Understanding the OpenFOAM Case Structure

After entering the `airFoil2D` case, I inspected the structure of the simulation directory.

The case contained:

- `0` folder: Contains initial conditions and boundary conditions for flow variables such as velocity and pressure.
- `constant` folder: Contains physical properties, mesh information, and flow modelling parameters.
- `system` folder: Contains numerical settings and controls required for running the simulation.
- `Allrun`: Script used to execute the simulation workflow automatically.
- `Allclean`: Script used to remove generated simulation results.

This helped me understand how OpenFOAM separates the physical setup, mesh information, and numerical solution process.

---

## Exploring the Constant Folder

I inspected the contents of the `constant` directory.

The folder contained:

- `polyMesh`: Contains the computational mesh information.
- `physicalProperties`: Contains fluid properties used in the simulation.
- `momentumTransport`: Defines momentum transport and turbulence modelling settings.

---

## Exploring the System Folder

I inspected the contents of the `system` directory.

The folder contained:

- `controlDict`: Defines simulation controls, output frequency, and execution settings.
- `fvSchemes`: Defines numerical discretization schemes used for solving the governing equations.
- `fvSolution`: Defines solver algorithms and convergence criteria.

---

## Inspecting the Computational Mesh

Before running the simulation, I inspected the mesh structure located in:

constant/polyMesh

The directory contained:

- `points`: Defines mesh vertex coordinates.
- `faces`: Defines surfaces connecting mesh points.
- `cells`: Defines computational volumes where equations are solved.
- `boundary`: Defines the physical boundaries of the flow domain.
- `owner` and `neighbour`: Define connectivity between mesh cells.

Understanding the mesh structure is important because CFD simulations solve fluid equations over these discretized regions.

---

## Day 1 Reflection

Today provided my first structured interaction with an OpenFOAM aerodynamic case. Instead of immediately running simulations, I focused on understanding how OpenFOAM organizes geometry, physical properties, mesh information, and numerical settings.

This foundation will support the next stages where I will run the simulation, visualize results in ParaView, and later modify the geometry for a flat plate versus NACA 0012 comparison study.

## First OpenFOAM Tutorial Case

After locating the available OpenFOAM tutorials, I selected the airFoil2D case because it provides an introduction to aerodynamic simulations and relates closely to my planned flat plate and NACA 0012 comparison study.

I created a CFD workspace inside the Ubuntu OpenFOAM environment and copied the tutorial case for further analysis.

The case was stored in:

/home/ubuntu/CFD_projects/airFoil2D

The case structure was examined by inspecting the main OpenFOAM directories:

- 0: Initial and boundary conditions
- constant: Physical properties and mesh information
- system: Solver settings and numerical schemes

This served as my first step toward understanding how OpenFOAM handles aerodynamic simulations before developing my own geometry.
