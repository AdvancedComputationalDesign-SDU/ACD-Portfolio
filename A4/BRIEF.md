# Assignment 4: Parametric Structural Canopy

![Example Canopy](images/a4_brief_image.jpg)

## Objective

In this assignment you will design and generate a **parametric structural canopy** in **Rhino 8 Grasshopper** using **Python 3 Script** components. Combine a **NumPy-driven heightmap** that shapes a NURBS surface, **tessellation** of the resulting surface, and **recursive, branching vertical supports**. You may reuse earlier rules, adapt them, or develop new ones for your canopy.

Use **at least three components** and choose how they connect. Implement **at least one canopy component using object-oriented programming (OOP)**. Present one complete canopy, one controlled comparison, and a detail showing where a support meets its target.

## Table of Contents

- [Learning Goals](#learning-goals)
- [Tasks](#tasks)
- [Getting Started](#getting-started)
- [Implementation Guidance](#implementation-guidance)
- [Submission Guidelines](#submission-guidelines)
- [Resources](#resources)
- [Academic Integrity and AI Tool Use](#academic-integrity-and-ai-tool-use)
- [Contact](#contact)

## Learning Goals

- Practice **parametric modeling** in Grasshopper with **Python 3**.
- Generate a 2D **heightmap** with **NumPy** and scale its values to shape a NURBS surface in model units.
- Develop a **tessellation strategy** for the canopy surface.
- Build **recursive branching** supports with controllable parameters and **seeded randomness**.
- Use **rhinoscriptsyntax** to construct, query, and validate geometry.
- Use a Python class to model a geometric entity, its state, and a decision that affects the canopy.
- Explore **parameterization, reproducibility**, and clear communication of methods and results.

## Tasks

### Implement the Parametric Canopy

Complete the three design tasks below, using at least one Grasshopper Python 3 component for each. You can add components and choose which geometry and parameters pass between them.

1. **Generate Surface**
   - Generate a heightmap, map its samples across the canopy footprint, and scale the heights to the intended elevations.
   - Use your footprint, grid spacing, vertical scale and field parameters as inputs. Output the NURBS reference surface. The lifted points can help you check one sample.

2. **Generate Supports**
   - Grow recursive 3D supports from chosen roots. Define the branching and stopping rules, including how a terminal branch meets its target and what happens if it misses.
   - Use the surface, root points and your branching parameters as inputs. You can also use attachment targets from the panels. Output the support curves and verified contact points.

3. **Generate Panels**
   - Tessellate the roof using the surface and your layout parameters. Choose a panel type and decide how to distribute it.
   - Output the panel geometry. You can also share fit measurements, panel edges or shared vertices if another component uses them.

Use **object-oriented programming (OOP) in at least one part of your canopy definition**. Choose where an object's decisions would affect your design. You may use OOP for both branching and panelization.

**Possible agents to explore**

- A **branch agent** owns its start, heading, length and depth. Its method can decide when to produce children, stop or attach. To spread support contacts more evenly, it could use the points where other branches already meet the roof to steer a new tip toward a gap.
- A **shared grid vertex agent** owns one position used by neighboring panels. It can use their fit to decide whether to move their common corner.
- A **panel agent** owns a surface region and its fit measurement. It can keep or subdivide that region, taking account of how its edges meet neighboring panels.

You may choose another geometric object. Show what one instance remembers, what its method decides, and where that decision appears in your canopy.

### Generate and Compare Outputs

Present **one controlled comparison**. Change one parameter and keep the other settings and random seed fixed. You can also compare an initial and refined panel layout, or compare procedural and OOP versions of the same A4 branching rule at identical inputs. One of the views can show the complete canopy.

### Visualization

- Use clear preview styles. You can map thickness or color to panel fit or branch depth.
- Export clean images suitable for documentation. Include a close-up of one terminal contact with its target.

### Explore Advanced Concepts (Optional)

- **Attraction and repulsion** are ideas you might draw on from A2. A repulsion rule might keep an entrance or circulation volume clear, or an attraction rule might guide tips toward the roof, a seam or a shared vertex.
- **Pruning** can remove terminal branches that reach their growth limit without making contact. Keep branches that still lead to an attached tip.

These are possible directions. You may explore a different geometric relationship that serves your design.

### Documentation

- Present a detailed write-up of your project in `README.md`.
- Include pseudo-code, technical explanations, parameter tables (with any random seeds), and images of your results.
- Discuss challenges faced and how you addressed them.

<a id="instructions"></a>

## Getting Started

1. **Clone the Repository**
   - Clone your individual assignment repository to your local machine.

2. **Set Up Your Environment**
   - Open [parametric_canopy.gh](parametric_canopy.gh) in Rhino 8 Grasshopper, or adapt an earlier definition. The starter connects the surface output to both Generate Supports and Generate Panels. Its three Python 3 Script components contain the same comments and TODOs as the accompanying files. Geometry will appear as you implement the scripts.
   - Adjust the suggested inputs, outputs and connections for your canopy. [Surface outline](surface_generation.py) · [Supports outline](branching_supports.py) · [Panels outline](adaptive_panelization.py)

### Repository Structure

```text
Assignment4/
├── README.md                # Final write-up and images
├── BRIEF.md                 # Assignment handout (this file)
├── parametric_canopy.gh     # Grasshopper starter with the three components
├── surface_generation.py    # Generate Surface
├── branching_supports.py    # Generate Supports
├── adaptive_panelization.py # Generate Panels
├── ...                      # Your additional component scripts or shared modules
└── images/                  # Output images
```

Keep one matching `.py` file for each Grasshopper Python 3 component, including any you add. You can also add Python modules for shared classes or helper functions.

## Implementation Guidance

1. **Implement the Canopy**
   - You may reuse code from previous assignments where it fits your canopy, adapt or improve earlier rules, and write new code for the remaining parts. Preview the surface, panels and supports together. Inspect one terminal connection and trace one decision made by an instance of your chosen class.
   - To attach supports to seams or shared vertices, generate the panels first and pass the chosen geometry to the supports. Another option is to generate supports first and use their contact points to guide the panel layout. The dotted wire below illustrates the first option.

   ```mermaid
   flowchart LR
       accTitle: Canopy component connections
       accDescr: The surface feeds the panels and supports. The panels can also supply attachment targets to the supports.
       S[Generate Surface] -->|surface| P[Generate Panels]
       S -->|surface| B[Generate Supports]
       P -. optional attachment targets .-> B
   ```

2. **Customize Parameters**
   - Drive parameters via Grasshopper sliders and value lists. Record the settings and seed for each run in your comparison.

3. **Generate & Save Outputs**
   - Export images to `images/` with descriptive names. Use a consistent viewpoint for the comparison.

4. **Document**
   - Write your report in **`README.md`** with pseudo-code, parameter tables, discussion of methods, and the resulting images.

5. **Version Control**
   - Make regular commits with meaningful messages and push to your repository.

6. **Review & Finalize**
   - Ensure code runs without errors, is readable, and clearly parameterized. Check that each component's code matches its `.py` file. Reopen your Grasshopper definition and reproduce the canopy using the settings in your report.

### Integration Challenges

Focus on these specific integration issues and address them in your report.

- **Heightmap → Surface Mapping & Scaling**
  - Explain how you map field samples onto the footprint and convert a height value into an elevation. For one sample, compare its expected elevation with the Z coordinate of the lifted point in model units.
- **Branch–Surface Intersections & Graceful Attachment**
  - Ensure terminal branches meet the chosen roof surface, panel edge or shared vertex. In your attachment detail, identify the target and compare the endpoint gap with your tolerance in model units. Tools such as `rs.CurveSurfaceIntersection`, `rs.CurveEndPoint` and `rs.CurveClosestPoint` can help you check contact with the intended geometry.
- **Geometry Thickness (Optional)**
  - Give physical thickness to panels and supports. For example, use `rs.AddPipe` with a radius that varies by branch depth or `rs.OffsetSurface` for a NURBS panel.

## Submission Guidelines

**What to Submit**

- Your working Grasshopper definition (`.gh`) and one matching `.py` file for every Grasshopper Python 3 component, including any components you add. Include any additional modules or data files your definition uses.
- A completed `README.md` with pseudo-code, explanations, settings, one example of an object's decision, and the Development Record and AI Assistance Record (or non-use statement).
- Images of the complete canopy, the controlled comparison and the checked attachment in `images/`. One figure can serve more than one purpose.

## Resources

- [Original A4 assignment brief](https://github.com/AdvancedComputationalDesign-SDU/Assignment4_Template/blob/cd7d270eedc507fc9d2212c90302a074e73ba541/BRIEF.md)
- **Rhino & Grasshopper**
  - [Rhino.Python Guides](https://developer.rhino3d.com/guides/rhinopython/)
  - [rhinoscriptsyntax reference](https://developer.rhino3d.com/api/RhinoScriptSyntax/)
- **Surface Tessellations**
  - [Voronoi diagrams](https://en.wikipedia.org/wiki/Voronoi_diagram)
  - [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation)
- **Object-Oriented Programming**
  - [Python tutorial on classes](https://docs.python.org/3/tutorial/classes.html)

## Academic Integrity and AI Tool Use

AI assistance is optional; no paid service is required. Explanations, feedback, debugging, refactoring, and implementation assistance are permitted. You remain responsible for submitted code, tests, figures, mathematics, and writing, including adapted or manually retyped generated material.

In your **AI Assistance Record**:

1. **Tools and scope:** Name each interface, model/version where known, approximate date, mode (chat, autocomplete, or agent), and affected parts of the submission.
2. **Selected interactions:** Include two or three consequential interactions where available: actual prompts or agent instructions, relevant response/code excerpts, and enough context to interpret them. Report fewer if fewer occurred. Summarize routine autocomplete with a representative accepted change when there was no prompt.
3. **Contribution and decision:** Identify the affected file/block and a before/after excerpt, diff, or commit. Explain what you accepted, adapted, or rejected and why. If assistance was conceptual only, say so. Credit an AI-supplied initial approach and explain how you developed it. An AI error or rejected suggestion is not required.
4. **Checks and learning:** State an expectation you can explain, a result you personally inspected, your conclusion, and what you learned or still question. Distinguish agent-written tests or agent-executed commands from your own interpretation. For agents, identify affected files or the relevant diff and retained changes. Reuse Development Record evidence where relevant.

A complete conversation history is not routinely required. Remove credentials and private personal information from excerpts. If you used no AI, state that explicitly and complete the same Development Record.

Permitted AI use itself attracts no penalty; students using no AI can meet every criterion. Prompt quantity or an AI-generated reflection alone does not establish understanding. Describe the actual development process and credit generated contributions. Cite original sources as well as acknowledging AI, and respect licenses.

Conceptual discussion and feedback are welcome. Your individual submission must represent your decisions and understanding; do not copy another student's solution or share a complete solution for others to submit. The [SDU generative AI rules](https://sdunet.dk/en/undervisning-og-eksamen/uddannelse/vejledning/gai) and course examination rules apply.

## Contact

If you have any questions or need assistance, please reach out via email or the course forum.
