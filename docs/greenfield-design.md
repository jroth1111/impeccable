# Greenfield design for public websites

Use Impeccable’s [new visual work workflow](../skill/reference/new-work.md) for the first visitor-facing route of a greenfield public website. The [greenfield reference](../skill/reference/greenfield-public-web.md) runs inside its existing discovery, concept decision, implementation and finish stages. For a published install that predates this source change, give the agent this page and ask it to apply the reference during new work.

## Start with material from the subject

Identify the primary visitor task, the content the site can actually publish, and any required launch states. Collect real, rights-cleared material. For each reference, name one specific decision it informs, such as image scale or caption placement. When publishable imagery is unavailable, prototype with type and verified copy and record the missing asset.

## Choose the structure

Use one set of assets and copy across three materially different opening compositions. Compare a focal item, a short sequence, and a task-led opening when those structures make sense for the brief. Show the same phone and desktop viewports for all three. Keep the primary action and information equally accessible. Compare the three on task clarity, visual specificity and the ability to deliver within the project budget. Record the chosen composition, its focal element, primary action and publishable asset. Use this decision for implementation. Save the approved visual rules in the project’s one DESIGN.md after the opening renders.

## Build one opening in the real stack

Render the selected opening as HTML and CSS on the actual route or a minimal route in the production stack. Use the eventual responsive image pipeline and fallback state. Check the full first screen on a phone before building supporting sections. A photo failure should leave the headline, essential facts and primary action usable. Capture the successful crop and the failed-image state. Carry the accepted color and type roles, crop rules, spacing and motion behavior into DESIGN.md. Keep the route-specific decision in the surface brief.

## Review the render before looking at lint

Read the first phone and desktop captures without consulting detector output. Name the detail a visitor could remember and locate the primary action in both. Review asset credit, factual copy and how the composition survives a missing image. Then run the project’s existing automated checks. Treat any additional specialist lint as advice and reproduce the finding before allowing it to change the approved design.

For a material correction, [keep the reviewed captures and compare the corrected page under the same conditions](../skill/reference/finish-evidence.md). If a signature animation ships, review the still, the important transitions and the reduced-motion view on the actual route.

## Verify the page visitors will receive

- Check representative phone, tablet and desktop widths and the minimum supported width. Capture the opening and the key task state at each relevant size.
- Follow the primary action with touch and keyboard. Inspect visible focus, meaningful sequence, overflow, crops, loading and failure states. Include reduced motion and a failed image request.
- Make the page useful as HTML before JavaScript loads. Use sized responsive media and prefer native disclosure for optional details. Use motion when it explains a change of state and keep that change immediately reversible.
- Check the project’s actual performance limits against the emitted build and the intended hosting path. Record the initial network payload and optional media separately. Use the project’s own cache and publication rules for withdrawable content.
- Measure performance separately from layout and copy. Record compressed bytes, request count and selected image dimensions on a cold load under the project’s agreed conditions. Compare repeated local measurements under the same setup and report field data separately.
- Record each mandatory check as passed, failed or unverified, with the route, viewport and observed result. A broken primary action, unsupported factual claim, failed required accessibility check or breached project budget blocks release. A skipped run or a stop with open findings leaves those checks unverified. Report advisory findings separately.

## Verify that the workflow adds value

If comparing against the upstream workflow, hold the model, reference assets, brief, stack and iteration budget fixed within each coding agent. Compare the first screens without skill labels, then test the live action and the same failure states. Record median cost and payload and any direction-specific rework. Keep the extra checkpoint only when it improves recall or catches a material defect without making the main task harder.

This playbook adapts subject-led design from [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md), the opening-screen checkpoint from [Hallmark Custom](https://github.com/Nutlope/hallmark/blob/main/skills/hallmark/references/direction.md), browser checks from [Taste](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md), durable documentation from [Google DESIGN.md](https://github.com/google-labs-code/design.md), and interaction guidance from [Emil Kowalski](https://github.com/emilkowalski/skills/blob/main/skills/animate/SKILL.md). It uses the browser available to the project and requires no additional design plugin.

For the source comparison, selection decisions and validation, see [Visual refinement synthesis](visual-refinement-synthesis.md).
