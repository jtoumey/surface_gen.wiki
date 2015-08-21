

### Choose a method for creating a geometry file representing a converging-diverging nozzle.
* **Basic Input File:** Supply an input file containing _x_ vs. _z_ coordinates for one curve of the nozzle. The code either reflects the curve (2D) or rotates the curve (3D).
* **Hermite Interpolation:** Enter the parameters that describe a few important points along the nozzle. The code uses Hermite interpolations with a specified granularity to complete the curve. Then, the code either reflects the curve (2D) or rotates the curve (3D).
* **Polynomial Interpolation:**
