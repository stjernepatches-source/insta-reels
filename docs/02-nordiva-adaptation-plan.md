# Adaptation Plan — Bringing the Format to nordiva.ai

> **Assumption (verify before scripting):** public sources describe nordiva.ai as
> "Antigravity — Retell Agent Builder": build AI **voice agents** in seconds by
> describing your business, toggling features, and deploying conversational flows
> to Retell AI. The plan below targets that product. If nordiva.ai is something
> else, the structure holds — swap the demo steps.

## Why this format fits nordiva.ai almost 1:1

The Lovable reel sells "build a website for a local business in a minute, charge
$500." nordiva.ai has the same shape of pitch, arguably stronger:

- Local businesses **miss calls constantly** (job sites, after hours, lunch rush).
  A missed call is a lost job — more visceral than "no website."
- The deliverable is a **working phone number you can call live on camera** — a far
  better reveal than scrolling a webpage. The viewer *hears* the AI close a booking.
- The agency angle is identical: find business → build agent in nordiva → demo it
  to the owner → charge setup + monthly retainer (recurring, unlike a website).

## The nordiva.ai version, scene by scene

| # | Time | Layout | Content |
|---|------|--------|---------|
| 1 | 0:00–0:14 | Clip top / reaction cam bottom | **Hook clip options:** (a) any viral podcast clip about missed calls costing small businesses money / AI receptionists / "charge local businesses $500/mo for AI"; (b) if no clip clears fair-use comfort, self-shot hook: call a real local business at 7pm, get voicemail, cut to camera: "this roofer just lost a $9,000 job. I fixed it in 2 minutes." |
| 2 | 0:14–0:16 | Full-frame face | "Here's exactly how you do it." |
| 3 | 0:16–0:24 | Screen top / face bottom | Google Maps: "I looked up **plumbers** in [town] — called three, **nobody picked up**." (Show the call going to voicemail = the "no website" gap moment.) |
| 4 | 0:24–0:30 | Screen top / face bottom | Copy the business's info from its Google profile: name, services, hours, reviews. |
| 5 | 0:30–0:38 | Screen top / face bottom | **The product moment:** open **nordiva.ai**, type the magic prompt: "Build a phone agent for [Business] that answers calls, quotes [service], and books appointments." Toggle features on camera. |
| 6 | 0:38–0:44 | Screen top / face bottom | Paste the Google info, hit deploy. Show the agent + phone number going live. |
| 7 | 0:44–0:54 | Screen top / face bottom | **The reveal (the money shot):** call the number on speaker, live. The AI answers as the business, quotes a price, books a slot. Captions transcribe the AI's lines. |
| 8 | 0:54–1:05 | Full-frame face | "Present this to the owner, charge $500 setup plus monthly, and you're done. Want the exact prompt? Drop a comment." |

**Key upgrade over the source video:** Scene 7. The Lovable reel scrolls a static
site; you get an audible, real-time conversation. Lean everything into that.

## Caption & edit spec (copy the source exactly)

- 9:16, 720×1280 minimum; static splits, no motion graphics.
- Captions: bold white, 1–3 words, centered at the panel seam, **yellow highlights**
  on: business niche, "nobody picked up", "nordiva dot ai", the price, "you are done".
- Jump-cut every 2–4s; total runtime 55–70s.
- End-frame CTA = comment bait ("drop a comment for the prompt"), not a link.

## Production pipeline (in order of leverage)

### v1 — Manual (this week, zero build)
1. Pick a niche + town. Verify a real business with missed calls.
2. Screen-record: Maps search → profile copy → nordiva build → deploy.
3. Film webcam track (single take, bedroom-grade is correct for the genre).
4. Record the live phone call to the agent.
5. Edit in CapCut (auto-captions + manual yellow keywords). Ship 3 variants
   (different niches: roofer / dentist / restaurant) and let the data pick.

### v2 — Templated (after first winners)
Build a repeatable kit so each new reel is ~30 min:
- A fixed CapCut/Premiere template with the 3 layouts and caption style.
- A script template with slots: `{niche}`, `{town}`, `{pain_stat}`, `{price}`.
- A prompt library for the nordiva demo per niche.

### v3 — Semi-automated (what this repo could become)
A pipeline that assembles the reel from parts, since every episode is the same
skeleton with different slot values:
1. **Input:** niche + town + business (Maps/Places API).
2. **Auto screen-capture:** Playwright drives Maps + nordiva.ai, records the
   browser session (the real product UI — never fake this part).
3. **Script generation:** LLM fills the script template; TTS or creator VO.
4. **Talking-head track:** creator batch-films generic narration takes once;
   reuse across episodes (or generate with Higgsfield/avatar tooling — flagged
   clearly if synthetic).
5. **Assembly:** ffmpeg — stack splits, burn karaoke captions (ASS subtitles with
   per-word timing + yellow keyword spans), concat scenes.
6. **The live call** stays real and manual — it's the proof; don't automate the receipts.

### What NOT to automate
- The reveal call (authenticity is the product).
- The hook clip selection (taste + rights judgment).
- Faking results. The format works because it's receipts; synthetic receipts
  eventually burn the account.

## Rights note on the hook clip

The source reel reuses a Gary Vee podcast clip — common in the genre, but it rides
on tolerated infringement. Safer equivalents: clips with explicit clip-license
programs, your own "cold call goes to voicemail" hook, or stitching/remixing within
Instagram's native tools.

## Success metrics for the first batch

- Hook: 3-second retention > 70% (the clip + promise must hold).
- Mid: retention cliff at the product moment (scene 5) < 15% drop — if bigger, the
  setup ran long; tighten scenes 3–4.
- CTA: comments asking for "the prompt" — that's the lead-gen signal, reply with
  a nordiva.ai link or DM automation.
