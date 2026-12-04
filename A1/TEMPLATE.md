# Assignment 1: [Your project title]

Copy this file's contents into `README.md`, replacing its current contents, and complete your report there. Replace prompts and placeholders with your project documentation. You may combine or reorganize sections while retaining all required evidence. Cross-reference figures, code, checks, and AI evidence instead of repeating them. Follow [BRIEF.md](BRIEF.md) for the requirements and [partial NumPy examples](BRIEF.md#partial-numpy-examples).

## Contents

- [Algorithm and Parameters](#algorithm-and-parameters)
- [Technical Explanation](#technical-explanation)
- [Results](#results)
- [Development Record](#development-record)
- [AI Assistance Record](#ai-assistance-record)
- [References](#references)

## Algorithm and Parameters

State your visual question. Give pseudo-code, mathematical expressions, or precise steps describing:

1. The square coordinate domain and `N × N` sampling.
2. Continuous components and their interaction, in calculation order.
3. Seeded random parameters, continuous channel rules, and RGB range handling.
4. The continuous height mapping from the same composition.
5. Boundary treatment, cropping, sample selection, checks, and exports.

Explain the rule closely enough to follow without reading all the code. See the brief's [algorithm outline](BRIEF.md#an-algorithm-outline) for a starting sequence. A flowchart or intermediate-field diagram may accompany your explanation. Mathematical functions need not use Python `def`.

| Setting | Your recorded value or rule |
| --- | --- |
| Environment and execution | [Python/library versions, extra dependencies, run instructions] |
| Domain and sampling | [x/y bounds with equal spans; N; RGB shape `(N, N, 3)`] |
| Design parameters | [Names, values, and visual roles] |
| Randomness | [Seed and realized random values] |
| Channels and value treatment | [RGB rules and any remapping or clipping] |
| Height and display | [Height rule, axis limits, vertical aspect ratio] |
| Sampling, boundaries, and orientation | [Surface samples, crop/shifts, display/export orientation] |

## Technical Explanation

In **at most 300 words**, connect your visual intention to the continuous functions, RGB relationships, observed structure, and height mapping. Explain why you selected this result and what the representations preserve or lose.

The algorithm, parameter table, captions, Development Record, AI evidence, and references are outside this limit. Keep them focused; one experiment can support several sections.

## Results

For each image example below, remove the surrounding triple-backtick lines so GitHub renders the image. Use your saved filenames and add a caption.

### Selected Square RGB Image

Identify a feature emerging from the interaction of fields or channels. Intermediate fields or channel views may support your explanation.

```markdown
![Selected RGB composition](images/my_pattern.png)
```

### Matching Colored Surface

State the continuous height mapping, axis limits, and displayed vertical aspect ratio in the caption. Explain what this representation reveals or loses. The perspective figure itself need not be square.

```markdown
![Surface derived from the same composition](images/my_surface.png)
```

### Three-Value Parameter Study

Show three labeled square variants for **one meaningful parameter**. Record values and common settings. Hold the domain, resolution, other settings, seed, and other realized random parameters fixed. Your selected final composition may be one variant. Include the prediction, observations, and selection rationale here or refer to the Development Record.

Any discrete glitch experiments are separately labeled optional extras; retain the required continuous image, surface, and study.

## Development Record

Every student completes this record. A compact table or short illustrated narrative is welcome. Use [the worked check in the brief](BRIEF.md#a-small-check-and-a-model-explanation) to judge the level of reasoning.

- **Intention and prediction:** What relationship did you investigate, and what did you expect before a chosen experiment? Credit the source of your initial approach.
- **Meaningful revision:** Show the relevant before/after expression, code excerpt, diff, or commit. Explain your decision and its effect.
- **Study conclusion:** What did the three parameter values reveal, and why did you select the final settings? Refer to the comparison figure.
- **Numerical and sampling checks:** Include one small calculation or intermediate-field check and a finer-resolution comparison of the same rule/domain with random parameters and coordinate displacements fixed. Record expectations, observations, and conclusions. Also compare any reduced surface with its full-grid view.
- **Learning and limitations:** Explain what you understand better and what remains uncertain.

The same figures, revision, or check can support multiple entries. Record meaningful steps in Git as you work; see [Git checkpoints](BRIEF.md#git-checkpoints).

## AI Assistance Record

Follow the [AI policy](BRIEF.md#academic-integrity-and-ai-tool-use). If you used no AI, write **“I did not use AI tools for this assignment.”** and omit the tool/interaction prompts below. Retain the Development Record.

### Tools and Scope

Name each interface, model/version where known, approximate date, mode (chat, autocomplete, or agent), purpose, and affected parts of the submission. Unknown details can be stated as unknown.

### Selected Interactions

Select **two or three consequential interactions where available**, or fewer if fewer occurred. For each:

1. **Request and response:** Include the actual prompt or agent instructions and a relevant response/code excerpt. For routine autocomplete without a prompt, identify a representative accepted change.
2. **Contribution:** Identify the affected file/block and a before/after excerpt, diff, or commit. If assistance was conceptual only, state that. Credit an AI-supplied initial approach.
3. **Decision:** Explain what you accepted, adapted, or rejected and why. An AI error or rejection is not required.
4. **Check and learning:** State your expectation, the result you personally inspected, your conclusion, and what you learned or still question. Distinguish agent-created tests or executed commands from your own interpretation. Refer to existing development evidence where relevant.

For coding agents, identify affected files or relevant changes and what you retained. A full transcript is not routinely required. Remove credentials and private personal information from excerpts.

## References

Credit course examples, code, algorithms, visual references, documentation, and other borrowed material. An AI acknowledgment does not replace original source references.
