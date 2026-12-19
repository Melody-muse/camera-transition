---
name: camera-transition
description: Camera movement, transitions and narrative logic learned from a Douyin AIGC animation creator (characters re-enacting famous paintings, myths and classic tragedies). Use when storyboarding or prompting short-form character animation (30s or ~2min, vertical or horizontal) that needs cinematic shot language: shot-size ladders, foreground occlusion layers, low-angle hero shots, over-shoulder tracking, symmetry/perspective, hard cuts with match anchors, and known-story-unknown-presentation narrative.
---

# Camera & Transitions Skill

Source study: 2026-12-19, sampled 11 high-like works (210k–501k likes) of a Douyin AIGC animation creator (159k followers, 8.328M likes, 149 works, one 102-episode series). He is an AIGC animation author, not a live-action shooter: his "camera" is generative shot language + editing, which transfers directly to AI animation storyboards and generation prompts. All sampled works are horizontal 16:9; vertical adaptation rules are at the end.

Honesty limits of the study: web-player sampling, not frame-by-frame. Exact transition frame seconds and BGM beat-matching were not confirmed. Occlusion transitions, whip pans and speed ramps were not observed in the sample (not proof he never uses them).

## Core principle

Slow shots + hard cuts that jump shot size. Rhythm comes from cutting between framings, never from fast camera moves. Every cut must change shot size or viewpoint — never hard-cut within the same framing (jump-cut feel). No dissolves, no effect transitions in the sample.

## Camera movement （运镜）

1. **Shot-size ladder, one direction only.** Reveal type: extreme close-up → close-up → medium → wide (painting-activation works). Emotion type: wide → medium → over-shoulder → close-up (love/tragedy works). Never bounce back and forth.
2. **Foreground occlusion layer.** 8 of 11 sampled works open or peak with a foreground occluder: grass, reeds, tree trunk, door frame, suitcase, arm, candlestick. Triple duty: depth, voyeuristic "entering the painting" feel, and a ready-made transition mask.
3. **Low angle / ground level.** Shoot small characters from below (grass height, ground-level hoofbeats, reclining full body) to make them sacred or imposing — this is where the cute-vs-epic contrast comes from.
4. **Over-shoulder tracking** in the middle-late section for immersion: holding hands up stairs, pushing a cart, passing through a stone gate. Shallow depth of field, slight handheld feel.
5. **Symmetry + one-point perspective** marks fate/ritual moments: corridor, water reflection, centered black swan, long table. Camera only dollies along the axis, never pans sideways.
6. **Subject moves toward camera instead of dolly-in**: rearing horse, hand offering bread toward lens. Stronger impact, cheaper generation consistency.
7. **Defocused foreground + backlit silhouette opening**: atmosphere before information; focus pull completes the reveal.
8. **Speed curve is slow**: single shots run ~4–8s of slow push/pull/track. No whip pans, no fast pans, no sweeping aerial orbits (at most a small arc).

## Transitions （转场）

- **Hard cut is the default and nearly the only transition.** No dissolves/fades/effects observed.
- **Match cut on an anchor**: hands close-up → wide shot where the hands sit in the same screen position; cloth close-up → medium of the person holding that cloth; corridor vanishing point → table center. Anchors are hands, props, or the perspective center.
- **Direction match**: charging forward → passing forward through a gate; moving up toward light continues across the cut.
- **Reaction / prop hard cut**: action beat → tearful close-up; character → dagger/urn close-up (gaze or action points at the prop).
- **Occlusion masks are everywhere** (trunk, door frame, arm) even though a strict "occluder wipes the frame, cut underneath" instance was not confirmed — build occluders into shots so the option exists.
- **Style/space can hard-cut freely if the character/emotion anchor holds** — one sampled work cuts between oil painting, anime and manga line-art on the same character and motif.

## Narrative logic

- **Known story, unknown presentation.** Paintings, myths and classic tragedies have endings the audience already knows; suspense moves to "what does this version look like / when is the full frame revealed / when does he turn around". Because of this, frame 0 can enter emotion directly — no setup needed.
- **Hook types (0–3s)**: face extreme close-up filling frame with a second character defocused in foreground; partial close-up that hides identity (hands, waist, cloth); foreground prop first (suitcase announcing departure before faces); dynamic imbalance wide shot (storm-tossed deck); deep-perspective tiny figure in a corridor; three-layer depth in one frame (foreground reeds / midground swan / background character).
- **Title carries suspense and tone** (one lyrical line or one dialogue meme line); sampled frames show no in-video subtitles or fancy text. Picture narrates alone.
- **Endings**: wide-shot freeze (painting type — built for screenshots/shares/looping) or close-up freeze (eyes/tears, narrative type). Head-tail echo close-ups (hand → eye) close the loop.
- **Series over single hits**: fixed tag set + one named collection; every episode is a variation on the same grammar.

## Reusable formulas

- **A. Painting reveal (~30s)**: partial extreme close-up hook (0–3s) → hard cut medium, slow pull → detail close-up (hand/eye) → match hard cut to wide freeze.
- **B. Enter-and-exit the painting (healing/landscape)**: foreground-occluded low angle pushes in → tracking/small arc close look → continuous pull-back rising to wide freeze.
- **C. Emotion tightening (1.5–2min tragedy/lyrical)**: wide event → medium relationship → over-shoulder occlusion → close-up + prop decision → optional back-view tracking exit.
- **D. Prop anchor**: prop close-up opening → match cut to the person holding it → daily-life tracking → head-tail echo close-up ending.
- **E. One-frame depth story**: foreground occluder + midground subject + background relationship character in a single opening frame; subsequent shots dismantle that spatial relationship via the shot-size ladder.

## Vertical (9:16) adaptation

- Vertical wide shots cannot spread left-right; build depth **top-to-bottom**: foreground occluder occupying the lower third, subject mid-frame, relationship character small in the upper background (formula E rotated 90°).
- Symmetry and one-point perspective are even stronger in vertical — use them directly.
- 30s vertical (A/B/E): 0–3s partial extreme close-up + defocused foreground occluder → 3–12s hard cut medium slow pull revealing character positions → 12–20s detail close-up match cut → 20–30s vertical wide freeze, hold ~0.5s still frame for screenshots and looping.
- 2min vertical (C/D): 0–5s prop/partial close-up hook → 5–30s depth-layered medium establishing relationships → 30–70s over-shoulder tracking daily progression (one character's shoulder/back as foreground, others mid/background) → 70–100s tighten to close-up + prop decision → 100–120s back-view exit or head-tail echo close-up.
- Note: no-subtitle works in his horizontal feed; vertical information-flow feeds punish it — keep one hook line of on-screen text at the opening if retention matters.
- Plush/soft materials reward the slow single shots (fur and light read better); impact moments use subject lunging toward camera instead of fast dolly-in.

## Storyboard checklist

- [ ] Shot-size ladder runs one direction for the whole piece
- [ ] Opening frame has a foreground occlusion layer or a partial close-up hook
- [ ] Every cut changes shot size or viewpoint; all transitions are hard cuts
- [ ] At least one match-cut anchor (hand / prop / perspective center), ideally planted early and paid off late
- [ ] One symmetry/perspective shot reserved for the fate/ritual moment
- [ ] Low angle used at least once to hero-ify the small character
- [ ] Single shots 4–8s slow move; no whip/fast pan
- [ ] Ending is a wide freeze or close-up freeze, held ~0.5s
- [ ] Title is one lyrical/dialogue line carrying the suspense
