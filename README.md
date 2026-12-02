# Flexible Manufacturing System

A team hackathon project that simulates a manufacturing cell for two
product variants. Both variants use the same production line, with the
barcode determining whether each part is painted red or blue.

## How it works

1. The cell reads the part’s barcode and assigns its paint colour.
2. A SCARA robot loads the part onto a three-position turntable for
   cleaning, painting, and curing.
3. A conveyor carries the part to a vision sensor for colour inspection.
4. A sorting gate sends the part to the finished or reject bin.

## Project files

- [Demo video](fms-demo.mp4)
- [CoppeliaSim scene](fms-scene.ttt)

To inspect the scene, download `fms-scene.ttt` and open it in CoppeliaSim
using **File → Open Scene**.

The full hackathon setup used OpenPLC for sequencing and a Python bridge
to exchange signals with CoppeliaSim. This upload includes the scene and
recorded demo. The standalone OpenPLC project and Python bridge files
were absent from the archive.
