# ACC2N_AGV_0.1a Civil Arena CAD

## Files
- `ACC2N_AGV_0.1a_Civil_Arena.dxf`: editable 2D CAD plan with layers, dimensions, obstacle blocks, surface zones, safety boundary, illustrative route and ramp side-elevation detail.
- `arena_map_16x12.csv`: 0/1 occupancy grid (16 columns x 12 rows; 0 free, 1 obstacle).
- `terrain_map_16x12.csv`: terrain classes (0 normal floor, 1 hard floor, 2 ramp, 3 gravel).

## Units and geometry
DXF model space is in millimetres. Arena envelope is 8000 x 6000 mm. The 500 mm inner line represents the stated operational safety buffer. Ramp detail uses a 2000 mm horizontal run at 15 degrees, giving a calculated rise of 535.9 mm.

## Important limitations
This is a 2D CAD layout traced from the supplied concept plan, not a finished 3D solid model. The obstacle and zone positions are taken from the supplied plan image and should be checked against a fully dimensioned organiser drawing. The route is illustrative, not a validated AGV path or physics simulation. The CAD does not prove vehicle traction, ramp climbing, collision clearance, or payload performance.
