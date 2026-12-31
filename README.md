# Will both sockets fit?

This [vacuum hose adapter](https://web3dcad.com/en/tutorials/3d-printed-vacuum-hose-adapter) joins two smooth male ports. The example assumes 50 mm and 32 mm outside diameters. Check each port at the mouth and again at the intended insertion depth. A rib or a taper can stop a socket that fits at the lip.

## Inspect the supplied mesh

Open **adapter.stl** in millimeters at 100%. The part should span 80 mm along Z. Each end has a 20 mm straight section. Slice the part lengthwise in preview and check for an uninterrupted passage through the 40 mm transition.

| Port OD | Sketch diameter | Target bore | Approximate mesh opening |
| --- | --- | --- | --- |
| 50 mm | 54.4 mm | 50.4 mm | 50.37 mm |
| 32 mm | 36.4 mm | 32.4 mm | 32.37 mm |

## Adjust one end independently

1. Add 0.4 mm to the measured port diameter for a first trial. Add twice the 2 mm wall thickness to get the outer circle diameter.
2. In [Web3DCAD](https://web3dcad.com/en), center both circles on the Z axis, one at Z = 0 and the smaller at Z = 40 mm. Loft them into a single solid.
3. Extrude each flat cap outward by 20 mm. The large end reaches Z = -20 mm and the small end reaches Z = 60 mm.
4. Shell inward by 2 mm, selecting both caps for removal. Compare the selection count with **shell.webp** below.

![Shell preview with two end faces selected for removal](shell.webp)

## Test before printing the full reducer

Cut a short ring from each straight section in the slicer. Keep the intended orientation, material and perimeter settings. Label the rings by port size. If only one binds, change that sketch diameter and repeat its ring test. Scaling the whole mesh changes the other socket too.

Original design and image by Danielle, tutorial reviewed by Julian. AI-generated exercise. Mesh dimensions were checked digitally. Retention, sealing and printed fit remain untested.