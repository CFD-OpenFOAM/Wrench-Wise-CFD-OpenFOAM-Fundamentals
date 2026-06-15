# OpenFOAM Fundamentals — Course Assets

Exercise assets for the **OpenFOAM Fundamentals** course by [Wrench Wise](https://www.wrench-wise.com).

## Structure

```
OpenFOAM-Fundamentals-Assets/
├── Module-0/          # CFD Essentials & OpenFOAM Workflow
│   ├── Ex0.1_pitzDaily/   → Copy from $FOAM_TUTORIALS (see note inside)
│   ├── Ex0.2_pitzDaily/   → Copy from $FOAM_TUTORIALS
│   ├── Ex0.3_pitzDaily/   → Copy from $FOAM_TUTORIALS
│   └── Ex0.4_pitzDaily/   → Copy from $FOAM_TUTORIALS
│
├── Module-1/          # Meshing in OpenFOAM (blockMesh)
│   ├── Ex1.1_cavity/      → Copy from $FOAM_TUTORIALS (see note inside)
│   ├── Ex1.2_pipe_wedge/  → Base case provided (write your own blockMeshDict)
│   ├── Ex1.3_cylinder_ogrid/  → Base case provided
│   └── Ex1.4_cylinder_project/ → Base case + arc-based reference
│
├── Module-2/          # snappyHexMesh Deep Dive
│   ├── Ex2.2_t_junction/    → STL geometry provided
│   ├── Ex2.3_ahmed_body/    → STL geometry provided
│   └── Ex2.4_exhaust_port/  → STL geometry provided
│
└── Module-3/          # Turbulence Modeling
    ├── Ex3.1_flat_plate/  → Build from scratch (see note inside)
    └── Ex3.3_pipe_flow/   → Reuse pipe wedge from Module 1
```

## Requirements

- **OpenFOAM v2506** (openfoam.com / ESI version)
- **ParaView** for post-processing
- WSL (Windows) or native Linux

## How to Use

1. Clone or download this repository
2. For exercises marked "Copy from $FOAM_TUTORIALS", copy the tutorial case from your OpenFOAM installation (instructions in the text file inside each folder)
3. For exercises with provided base cases (Module 1), the `0/`, `constant/`, and `system/` directories are included — you only need to write the `blockMeshDict`
4. For Module 2 exercises, STL geometry files are provided — you create the background mesh and snappyHexMeshDict
5. Refer to the exercise PDFs for full problem descriptions, tasks, and hints

## Exercise Overview

| Exercise | Geometry | What You Create | Difficulty |
|----------|----------|----------------|------------|
| 0.1 | pitzDaily | — (read-only exploration) | Beginner |
| 0.2 | pitzDaily | Run simulation, find reattachment | Beginner |
| 0.3 | pitzDaily | 4 turbulence intensity cases | Intermediate |
| 0.4 | pitzDaily | 3 Reynolds number cases | Intermediate |
| 1.1 | Cavity | blockMeshDict from scratch | Beginner |
| 1.2 | Pipe wedge | blockMeshDict (wedge + grading) | Beginner |
| 1.3 | Cylinder | blockMeshDict (4-block O-grid) | Intermediate |
| 1.4 | Cylinder | Convert arcs to project keyword | Intermediate |
| 2.1 | Sphere | snappyHexMeshDict (analytical) | Beginner |
| 2.2 | T-junction | snappyHexMeshDict (STL, internal) | Intermediate |
| 2.3 | Ahmed body | snappyHexMeshDict (external aero) | Intermediate |
| 2.4 | Exhaust port | snappyHexMeshDict (industrial) | Expert |
| 3.1 | Flat plate | y+ mesh comparison | Beginner |
| 3.2 | Flat plate | 3 turbulence model comparison | Intermediate |
| 3.3 | Pipe flow | Moody chart validation | Intermediate |
| 3.4 | Pitz Daily | 4-model sensitivity study | Advanced |

## License

Course materials © Wrench Wise. STL geometries provided for educational use only.
