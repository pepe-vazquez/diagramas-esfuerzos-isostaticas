# Plane statically determinate beams and frames

**Languages:** [Castellano](README.md) · [Galego](README.gl.md) · [English](README.en.md)

An interactive web application that computes and draws the reactions, the internal force laws and the axial force (N), shear force (V) and bending moment (Mf) diagrams of plane statically determinate structures: beams, bent beams, frames and bar structures. It shows the solution step by step so that students can check an exercise solved by hand. It was prepared as a learning tool for the course **Fundamentos Físicos para la Arquitectura 1** at the School of Architecture of A Coruña (Universidade da Coruña).

**Open the application:** https://pepe-vazquez.github.io/diagramas-esfuerzos-isostaticas/

The application is a single file, `index.html`. It needs no installation and no server of its own, and runs in any current browser on a computer, tablet or phone.

## Language

The header has three buttons, **ES / GL / EN**, to switch between Spanish, Galician and English without losing the structure on screen. You can also open the page directly in a language by adding `?lang=en` (or `?lang=es`, `?lang=gl`) to the address. The choice is remembered in the browser; if there is none, the browser language is used. The interface, help texts, warnings, the step-by-step solution and the 52 examples with their statements are all translated. Numbers use a decimal comma in Spanish and Galician and a decimal point in English. The symbols N, V and Mf do not change.

## What it does

- **Define the structure** with its supports and loads, in a list or directly on the drawing: roller (also rotated), pin, fixed support, two-pin link, internal hinges, sliders and a generic link; point loads, uniform and triangular distributed loads (also inclined) and moments.
- **Sketch diagrams** of N, V and Mf over the structure while the loads are moved.
- **Error warnings:** it checks whether the structure is statically determinate, indeterminate or a mechanism.
- **Reactions step by step**, with a sketch beside each equation and a check with ΣM at another point.
- **Internal force laws by segment**, in symbolic and numeric form, with a sketch and a table of values.
- **N, V and Mf diagrams** with the values at the key points and a readout under the cursor.
- **Trusses and composite structures**, and **solved past exam problems**.
- **Examples** to load, by family, and a random example to practise.
- **Undo and redo**, zoom and fit view.

## Sign convention

- Assumed reactions: x to the right, y upwards, anticlockwise moments positive. A negative reaction acts opposite to the assumed sense.
- Internal forces using the forces to the left of the section: N = −ΣF<sub>x</sub>, V = −ΣF<sub>y</sub>, and Mf is the clockwise moment of those forces. Using the forces to the right: N = ΣF<sub>x</sub>, V = ΣF<sub>y</sub>, and Mf is the anticlockwise moment.
- Diagrams: negative values (⊖) upwards and positive values (⊕) downwards. In frames and structures that enclose a space, positive values are drawn on the inside and negative values on the outside.

## Solving criteria

The app reproduces the calculation a student does by hand. These criteria apply to every structure and must not be lost in future versions:

- **If the perpendicular distance from the moment point to the force is direct, it is used.** It is direct if it can be read from the drawing without any calculation: the horizontal distance for a vertical force, the vertical one for a horizontal force and, for an inclined force, the distance measured along the member perpendicular to it that joins them (R·s).
- **If it is not direct, the force (load or reaction) is resolved into x and y.** Each component is multiplied by its own distance: the vertical one by the horizontal distance, and the horizontal one by the vertical distance. A distance that needs a sine, a cosine or Pythagoras away from the members is never used.
- The same applies to the **final check** and to the **segments**. In the segments, for N and V, forces are also resolved along the member (∥) and perpendicular to it (⊥).
- Reactions are found with ΣF<sub>x</sub>, ΣF<sub>y</sub> and ΣM; no other projection directions are used.
- The sketches show the components of inclined forces, with the same text as in the equation.
- **All dimensions and distances in metres with 2 decimals**: equations, sketches, segments and tables.

## Repository structure

| File | Contents |
|---|---|
| `index.html` | The application: HTML, styles and code |
| `README.md`, `README.gl.md`, `README.en.md` | This document in Spanish, Galician and English |
| `LICENSE` | MIT licence |

## Version

**v.06.3** (December 2026): language switch between Spanish, Galician and English. The full version history is in the [Spanish README](README.md).

### Revision of v.06.3

- **Step-by-step reactions in every example:** when the usual equations are not enough, the structure is split into substructures at its connections and the path with the fewest operations is followed.
- **Equations without unnecessary projections:** a force parallel to the axis enters whole (no sin 90°), and a force with no component, or passing through the moment point, is left out.
- **Inclined loads** are drawn with their resultant and components, and the moment sketches include the decomposition and the dimensions.
- **Distributed loads:** the value is always per metre of bar (total q·L). Global and Local only set where the angle is measured from.
- **Method of sections** also in the truss substructure of composite structures.
- **Warning** when the geometry is close to a critical configuration.
- **Colours shared with the other apps:** loads in teal, reactions already calculated in violet, unknowns in pink, connections in dashed orange, tension in green and compression in reddish orange.
- **“Clear”** leaves a frame with two columns and a beam, with no supports or loads.
- **Hinges:** making a joint hinged releases every bar there, and a moment applied exactly at a hinge must be moved to one side.
- **Presentation:** labels kept apart in the sketches and the drawing, full equations on phones, and all texts translated when the language changes.

## Authorship and credits

- **Author:** Pepe Vázquez-Rodríguez, architect (PhD), member of the educational innovation group Design of Architectural Structures. Associate professor in Architectural Structures at the School of Architecture, Universidade da Coruña.
- The application was developed with Claude (Anthropic) as lead developer and ChatGPT as supervisor of the work. The Galician and English translations were made with Claude's help and are open to corrections.

## Licence

Distributed under the **MIT licence** (see `LICENSE`). You may copy, modify and redistribute the application freely, as long as the original authorship notice is kept. The institutional logos in the application belong to their respective owners and are not covered by this licence.
