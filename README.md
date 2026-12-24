ACC2N_AGV_0.1a_Civil

Civil Engineering Automated Guided Vehicle (AGV) Project

Student: Eric Yashim John
Repository: ACC2N_AGV_0.1a_Civil
Version: 0.1a

1. Project Overview

This project focuses on the conceptual design and layout planning of an Automated Guided Vehicle (AGV) operating within a defined test arena.

The project considers obstacle navigation, inclined ramp traversal, terrain variation and route planning.

2. Arena Specifications

- Arena dimensions: 8.0 m × 6.0 m.
- Safety buffer: 0.5 m.
- Ramp inclination: 15°.
- Ramp horizontal run: 2.0 m.
- Approximate ramp rise: 0.536 m.
- Mapping grid: 16 columns × 12 rows.
- Grid cell size: 0.5 m × 0.5 m.

3. Planned Navigation Sequence

The intended AGV route is:

1. Start point.
2. Navigate around obstacles O1, O2 and O3.
3. Climb the inclined ramp.
4. Traverse the gravel section.
5. Reach the designated goal.

4. Repository Contents

File| Description
Arena Drawing PDF| Printable arena layout drawing
CAD Package ZIP| CAD drawing, 3D concept source and mapping files
arena_map_16x12.csv| Arena occupancy grid
terrain_map_16x12.csv| Terrain classification grid
Assignment Report PDF| Project report and design documentation

5. Design and Mapping Approach

The arena is represented using a 16 × 12 grid. Each cell represents an area of 0.5 m × 0.5 m.

The occupancy map uses:

- "0" – Free space.
- "1" – Obstacle or restricted space.

Terrain classification is handled separately to distinguish traversable surfaces such as hard flooring, gravel and the ramp.

6. Software and Tools

- Onshape – CAD design environment.
- GitHub – Project file storage and version control.
- CSV – Arena and terrain mapping data.

7. Design Limitations and Further Work

The current submission represents a preliminary design and planning stage.

Further work is required to verify:

- AGV dimensions and turning clearance.
- Obstacle dimensions and positioning.
- Ramp stability, traction and load capacity.
- Gravel traversal performance.
- Complete 3D vehicle modelling and physical simulation.

The stated 20 kg ramp load is a design target and has not yet been experimentally or structurally verified.

8. Project Status

Version: 0.1a
Status: Preliminary conceptual design and documentation.

This repository contains the available project drawings, mapping data and report documentation. Outstanding design and simulation tasks are identified above.
