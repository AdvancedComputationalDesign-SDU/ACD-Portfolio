# Assignment 3: Adaptive Surface Panelization

> Complete this write-up and copy it into `README.md` before submitting. Replace the prompts with your own evidence.

## Run Instructions

Explain how to open `adaptive_panelization.gh`, how the two Python components connect, and how to reproduce each starting grid and the checkpoints you chose.

## Algorithm

Give short pseudo-code for the heightmap, lifted grid, NURBS surface, panel fit check, and strip-selection loop. Identify which functions handle each stage. Explain your strip score and what it favours. Show one decision with the fit tolerance, panel gaps, the areas if used, the winning score, and the inserted UV value.

## Settings

| Setting | Value |
| --- | --- |
| Height field, amplitude and XY footprint | |
| Source point spacing and resulting sample counts | |
| Starting U and V quad counts for each run | |
| Fit tolerance (model units) | |
| Grasshopper gradient bounds | |
| Strip ranking and tie-break | |

## Comparison

Include a 1 × 1 starting grid and at least one denser grid. Show pass 0 and the later checkpoints that best show how your rule refined each grid. Use the same viewpoint and colour scale. Mark where new lines improved fit and where gaps remain. If refinement stops early, show the last layout and explain why.

Repeat this table for each starting grid and add a row for each checkpoint you chose.

| Pass limit | Passes completed | Quad count | Panels over tolerance | Largest sampled gap |
| --- | --- | --- | --- | --- |
| 0 | 0 | | | |
| | | | | |

Explain how the starting grid affected where new lines appeared, how the fit changed, and how many panels it took to achieve that change. State which layout you would keep and why.

## Development Record

- **Prediction**. Where did you expect the initial layout to fit poorly?
- **Revision**. Describe a change you made and explain its effect.
- **Checks**. Show one height-to-Z sample, the coarse quad count, and one verified strip decision.
- **Conclusion**. Explain which result you would keep and what you learned.

## AI Assistance Record

Follow the [AI policy](BRIEF.md#academic-integrity-and-ai-tool-use). If you used no AI, write **“I did not use AI tools for this assignment.”** and omit the tool/interaction prompts below. Retain the Development Record.

A known field-to-Z sample, rectangular-grid check or panel comparison can support both records.

### Tools and Scope

Name each interface, model/version where known, approximate date, mode (chat, autocomplete, or agent), purpose, and affected parts of the submission. Unknown details can be stated as unknown.

### Selected Interactions

Select **two or three consequential interactions where available**, or fewer if fewer occurred. For each:

1. **Request and response:** Include the actual prompt or agent instructions and a relevant response/code excerpt. For routine autocomplete without a prompt, identify a representative accepted change.
2. **Contribution:** Identify the affected file/block and a before/after excerpt, diff, or commit. If assistance was conceptual only, state that. Credit an AI-supplied initial approach.
3. **Decision:** Explain what you accepted, adapted, or rejected and why. An AI error or rejection is not required.
4. **Check and learning:** State your expectation, the result you personally inspected, your conclusion, and what you learned or still question. Distinguish agent-created tests or executed commands from your own interpretation. Refer to existing development evidence where relevant.

For coding agents, identify affected files or relevant changes and what you retained. A full transcript is not routinely required. Remove credentials and private personal information from excerpts.

---

## References

*(List any resources you used or found helpful during the assignment.)*

- **Python for CAD Applications**:
  - Rhino.Python Guides
  - RhinoScriptSyntax Documentation

- **Grasshopper and GhPython**:
  - Grasshopper Primer

- **Mathematical Functions and Array Operations**:
  - NumPy Mathematical Functions
  - NumPy Array Indexing

---

*(Feel free to expand upon these sections to fully capture your work and learning process.)*
