Alfalfa is a web application designed to provide standardized IO access to Building Energy Models (BEMs) as they run for a variety of applications that require modeled buildings to be controlled.

- *modular*: Read/write interfaces for interacting with models are decoupled from modeling engine.  Thus, the specific modeling approach can be swapped out without updating downstream applications.
- *scalable*: Scale the number of workers to run many simulations in parallel.