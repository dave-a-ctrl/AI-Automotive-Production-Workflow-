# AI Automotive Production Workflow

**Chevrolet Corvette C7 · Unreal Engine · Procedural environments · AI automation**

I designed a workflow that takes an existing vehicle model through scene preparation, camera placement, environment assembly, paint variations and image retouching. The Corvette study uses **one scene, four camera angles and three paint finishes**.

I spent three weeks building and refining the workflow. I authored the procedural content generation (PCG) graphs in Unreal Engine, tested the results and decided which images to keep or send back for revision. AI handled execution across the five stages. The car and vegetation came from existing artist-built 3D assets.

[![Corvette C7 on a banked road in Unreal Engine, after correcting wheel contact](https://raw.githubusercontent.com/dave-a-ctrl/Unreal-Automotive-Pipeline/main/media/corvette-after.jpg)](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts)

*Placement study in Unreal Engine. [Inspect the original frame](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline/blob/main/media/corvette-before.jpg) or [compare all four tyres](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts).*

## How the workflow fits together

~~~mermaid
flowchart TD
    A[Existing Corvette model] --> B[Vehicle preparation]
    B --> C[Four camera views]
    C --> D[Environment assembly]
    E[My Unreal PCG graphs] --> D
    F[Existing vegetation models] --> D
    D --> G[Paint variants and renders]
    G --> H[ComfyUI and Banana 3]
    H --> I{My visual review}
    I -->|Revise| J[Identify the stage to revisit]
    I -->|Approve| K[Selected image]
~~~

The diagram shows the production decisions at a high level. I use the source scene and the original render to narrow down where an issue first appeared. A floating wheel calls for a scene correction. A spoke that changes only after retouching calls for a new edit.

| Stage | Automated work | What I look for |
| --- | --- | --- |
| Vehicle | Prepare the supplied C7 model for Unreal Engine. | Does it sit convincingly on the road in close-up? |
| Cameras | Position two three-quarter views, a slightly elevated side view and a wheel and headlight detail. | Does each angle reveal something distinct about the car? |
| Environment | Assemble the mountain road scene using my PCG graphs to distribute the existing conifers. | Does the road lead the eye into the valley while keeping the silhouette clear? |
| Materials | Apply silver, red and midnight blue paint with the camera and lighting held constant. | Can I compare how each finish picks up the same reflections? |
| Retouching | Process the render with ComfyUI and Banana 3. | Do the wheel spokes, lights and panel gaps still match the source? |

## A problem the render almost hid

The shadow under the Corvette made the tyres look grounded. Measuring each contact in Unreal Engine revealed that the rear right tyre was **16.6 mm above the road** while the front left was **14.4 mm inside it**. Lowering the car alone would have made the left side worse.

I checked the pose against the slope. The correction combined a 0.91° roll, a pitch change from −2.538° to −2.403° and a 4.1 mm drop.

| Clearance in mm | Rear right | Front right | Front left | Rear left |
| --- | ---: | ---: | ---: | ---: |
| Before | +16.6 | +9.2 | −14.4 | −9.0 |
| After | −3 | −4 | −3 | −4 |

Negative values indicate overlap. The slight final overlap visually approximates compression on rigid tyre meshes. [See the measurements, close-ups and Python example](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline#four-tire-contacts).

## Supporting work

**Checks on the Corvette**

- [Blender Vehicle Auditor](https://github.com/dave-a-ctrl/Blender-Vehicle-Auditor#corvette-c7-check) flagged 1,120 candidate vertices on a 2,193,994-face mesh. Some boundaries are intentional, so the tool selects candidates for inspection before any merge.
- [Unreal Automotive Pipeline](https://github.com/dave-a-ctrl/Unreal-Automotive-Pipeline) documents the road contact issue above and a separate placement test across 72 poses.

**Related experiments** use separate examples. They illustrate how I test individual parts of an automation system.

- [CGI Fidelity Inspector](https://github.com/dave-a-ctrl/CGI-Fidelity-Inspector) compares image details on a fictional coupe and highlights regions worth checking after an AI edit.
- [ComfyUI CGI to Photo](https://github.com/dave-a-ctrl/ComfyUI-CGI-to-Photo) isolates the effect of a lighting edit on a synthetic door panel with a fixed seed.
- [Creative Agents](https://github.com/dave-a-ctrl/Creative-Agents/blob/main/render-review.md) explains why I held an automotive render for further review when shallow depth of field made the car look miniature.

<details>
<summary>How I would measure time savings</summary>

For a matched comparison, start both runs from the same model and assets, use the same hardware, and require the same views, finishes, resolution and visual acceptance criteria. Record active artist time, unattended processing, elapsed time, rejected previews and revision rounds separately. Compare time per approved image and report one-off development effort separately from recurring production time.

The three weeks above describe development effort. A matched manual baseline is still needed to quantify time saved.

</details>

## Scope and credits

Workflow design, PCG graphs and visual review by [Valentin Gaulin](https://github.com/dave-a-ctrl). This public case study links to selected technical examples. The production scene, source assets, PCG graphs, prompts and orchestration scripts remain private. Each linked project has its own usage terms.
