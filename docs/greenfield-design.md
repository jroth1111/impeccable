# Greenfield design for public websites

Use this playbook with Impeccable when a public website has a clear visitor task and an open visual direction. Start with Impeccable’s [new visual work workflow](../skill/reference/new-work.md). The brief supplies the visitor task and delivery limits. This playbook supplies the evidence to collect from the first screen and the built page.

## Start with material from the subject

Identify the primary visitor task, the content the site can actually publish, and any required launch states. Collect real, rights-cleared material. For each reference, name one specific decision it informs, such as image scale or caption placement. When publishable imagery is unavailable, prototype with type and verified copy and record the missing asset.

## Choose the structure

Use one set of assets and copy across three materially different opening compositions. Compare a focal item, a short sequence, and a task-led opening when those structures make sense for the brief. Show the same phone and desktop viewports for all three. Keep the primary action and information equally accessible. Pick the option a visitor could identify again after seeing the first screen and use the approved direction as the implementation brief.

## Build one opening in the real stack

Render the selected opening as HTML and CSS on the actual route or a minimal route in the production stack. Use the eventual responsive image pipeline and fallback state. Check the full first screen on a phone before building supporting sections. A photo failure should leave the headline, essential facts and primary action usable. Carry the accepted color and type roles, crop rules, spacing and motion behavior into the project’s one DESIGN.md. Record route-specific decisions in the surface brief.

## Verify the page visitors will receive

- Check representative phone, tablet and desktop widths and the minimum supported width. Capture the opening and the key task state at each relevant size.
- Follow the primary action with touch and keyboard. Inspect visible focus, meaningful sequence, overflow, crops, loading and failure states. Include reduced motion and a failed image request.
- Make the page useful as HTML before JavaScript loads. Use sized responsive media and prefer native disclosure for optional details. Use motion when it explains a change of state and keep that change immediately reversible.
- Check the project’s actual performance limits against the emitted build and the intended hosting path. Record the initial network payload and optional media separately. Use the project’s own cache and publication rules for withdrawable content.
- Use Impeccable’s visual critique for hierarchy and specificity. Log measurements and still-open issues separately. Only claim checks that actually ran.

This playbook adapts subject-led design from [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md), the opening-screen checkpoint from [Hallmark Custom](https://github.com/Nutlope/hallmark/blob/main/skills/hallmark/references/direction.md), browser checks from [Taste](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md), durable documentation from [Google DESIGN.md](https://github.com/google-labs-code/design.md), and interaction guidance from [Emil Kowalski](https://github.com/emilkowalski/skills/blob/main/skills/animate/SKILL.md). It uses the browser available to the project and requires no additional design plugin.
