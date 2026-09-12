# Algorithmic Solver for Planar Frame Structures

A Wolfram Mathematica program that automates the complete structural analysis of 2D
frames: it classifies the system, solves for support reactions and internal forces, and
computes thermo-elastic deformations — starting only from the geometry and the support
devices entered by the user.

BSc thesis in Mechanical Engineering, Sapienza University of Rome.
Supervisor: Prof. Giuseppe Ruta.

## The problem

Solving a planar frame by hand means repeating the same sequence of constraint,
equilibrium and compatibility equations for every single exercise. It is long,
mechanical and error-prone, and it stops scaling past a handful of rigid bodies. The
goal of this work was to express that procedure once, symbolically, and let the computer
carry it out.

## What the program does

1. **Input.** The user declares the geometry and the support devices — pins, rollers,
   fixed supports, sliders, springs — through a guided front end, one exercise at a time.
2. **Constraint assembly.** Each device is written as a projection of the relative
   velocity along its constrained direction, and the equations are assembled into the
   Jacobian of the kinematic constraint system.
3. **Classification.** The system is classified by comparing its degrees of freedom
   (DoF), degrees of constraint (DoC) and the rank of the Jacobian:

   | Condition | Result |
   |---|---|
   | `DoC > DoF == rank J` | statically indeterminate |
   | `DoC == DoF == rank J` | statically determinate |
   | `DoF > rank J` | mechanism |

4. **Solution.** For mechanisms, the virtual rigid-body displacement field is solved
   first. The program then computes support reactions, internal force diagrams
   (axial N, shear T, bending moment M) and thermo-elastic deformations through the
   elastic line equation.
5. **Output.** Dimensioned diagrams are plotted per segment, together with the deformed
   configuration overlaid on the original one.

## Worked example

The thesis applies the program to a frame of 4 rigid bodies with 12 degrees of freedom,
one fixed support, two pinned supports and an internal slider — plus, in a second
variant, a thermal effect that requires replacing a flexible segment with an equivalent
pendulum. The program classifies the system correctly as statically determinate, with a
Jacobian of rank 12, consistent with its degrees of freedom and constraint.

## Repository contents

| File | Description |
|---|---|
| `TESI.nb` | Main notebook: constraint equations, classification and structural solution |
| `TESI (COMPILATA).nb` | The same notebook with all outputs evaluated |
| `Istruzioni.nb` | Usage instructions for the program |
| `TESI - Simone Sangiorgio.pdf` | Full thesis text (Italian), with the complete derivation |

## Requirements

Wolfram Mathematica (the notebooks use symbolic linear algebra and plotting; no external
packages are required). Open `TESI.nb` and follow `Istruzioni.nb` to set up a new
exercise.

## Method

The formulation rests on the principle of virtual work for the kinematic analysis, and on
Euler-Bernoulli beam theory for the elastic response. Working symbolically rather than
numerically means the results stay in closed form — reactions and diagrams come out as
expressions in the load `P` and the length `l`, not as floating-point values for one
specific case.
