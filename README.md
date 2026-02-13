# Tiny Cahn–Hilliard Inpainting Toy (Binary Images)

Just a small side project / notebook-style experiment:  
try to “heal” a damaged binary image with a Cahn–Hilliard-type PDE + a mask-based fidelity term.  
Mostly for learning: PDE intuition.

##### What’s inside (roughly):
- read PNG → resize → binarize (PIL + NumPy)
- add horizontal scratch corruption + produce a mask
- inpaint using an Eq.(7.1)-style evolution (finite-difference Laplacian, Neumann-ish boundary via edge padding)
- quick plots to see the evolution

##### Reference:

Bertozzi, Andrea, Selim, lu, and Alan, Gillette. "Analysis of a two-scale Cahn–Hilliard model for binary image inpainting".Multiscale Modeling & Simulation 6, no.3 (2007): 913–936.


