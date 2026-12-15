# From a grab to a finished piece

**Prism Crew · Product case study by Ruby Chan**

Once a 3D character exists, what makes someone play with it, come back, or take it into another setting? I used an independent browser game to break that question into things I could deliver and test.

## Three deliverables at a glance

- **A playable project:** The prototype includes characters, grabbing interactions, a collection, daily challenges and bilingual UI. The playable site and public demo have been published.
- **Files someone can act on:** A character can enter a keepsake preview and be exported as an STL with a separate quote brief. Preview and downloads were checked this round; physical printing and fulfillment remain unverified.
- **A testable next step:** The original handbook sets out newcomer observations, repeat-play questions, a content experiment and a keepsake pilot. These are experiment designs, with no user-growth or revenue results yet.

**My role:** I own the concept, naming, user hypotheses, experience flow, version priorities and acceptance decisions. I use Codex to implement and iterate on the prototype, and prepare the bilingual introduction, demo and public presentation.

## 01 | Decide why someone wants this particular grab

The starting idea was Gold Miner in 3D. Choosing the labels on the crystals led to another question: if a target reminded someone of a friend, would they want to bring that character back?

I kept a familiar action and added character recognition through labels and a chosen buddy. Players can choose a code they like or simply respond to the colors and faces. That put “who do I want to catch?” into the experience.

**Implemented:** Character labels, buddy selection, a collection and browser-local progress.

**Still to test:** Whether players actually think of a specific person, whether that changes their choices, and whether they return voluntarily. The imagined conversations in the handbook are design scenarios, not recorded user interviews.

## 02 | Make progress understandable

I defined the first value moment as making a successful grab independently and understanding what happened. An aiming cue makes the current target visible. Pause and restart provide space to understand the result, while free practice leaves room for another attempt.

I separate three checks: did the control respond, did the player understand the feedback, and did they use it to change their next attempt? A recorded replay can verify expected software behavior. Observation with actual newcomers is needed to assess clarity.

I also use autonomy, competence and relatedness from [game motivation research](https://selfdeterminationtheory.org/SDT/documents/2006_RyanRigbyPrzybylski_MandE.pdf) as interview lenses: could someone choose, explain an improvement, or think of another person? These lenses help form hypotheses; the research cannot validate this game on its own.

## 03 | One character, three acceptance contexts

I extended the character into a keepsake preview. Players can open the print studio directly, choose a character and style, rotate the preview, and download files to request a quote without first winning a round.

| Context | What I built | Acceptance question |
| --- | --- | --- |
| In the game | 3D characters, interaction and feedback | Can it open, respond, and keep feedback consistent with state? |
| In the preview | Style, character and finish selection, plus 3D inspection | Does the preview match the selection, and is the saved item clear? |
| In a maker handoff | STL export and a separate quote brief | Do the files download and pass geometry and dimension checks? Slicing and physical production need separate validation. |

![Actual keepsake preview from the prototype](assets/keepsake-preview.png)

The game visuals and printable geometry are built separately in this prototype. The practical lesson is to give each downstream context its own file and acceptance requirements. A successful STL download still needs to be followed by a check of physical production.

## 04 | Connect distribution to the next user action

The public introduction, bilingual copy and recorded demo are published. My next step would give each content angle a specific action to lead into, then observe whether people enter the experience.

| Audience | What the content offers | Intended next action |
| --- | --- | --- |
| People who remember familiar browser games | A short grabbing moment that recalls the original interaction | Open the game and complete the first grab independently |
| People interested in characters and collecting | Faces, names and buddy choices | Browse the collection and choose a companion |
| 3D creators and makers | The path from a character on screen to preview and files | Inspect a model, finish an export and give specific feedback |

**A proposed community experiment:** Use the existing daily challenge to ask, “How would you choose this grab?” Invite participants to show two approaches and explain their reasoning, then observe whether viewers return to try one themselves.

The activity has not run. I would record video views, game clicks, actual starts and further attempts separately. If people watch but do not start, inspect the entry point. If everyone copies the same move without trying a choice of their own, change the prompt.

## 05 | Let behavior guide the next investment

These are proposed observation definitions, with no deployed analytics or real-user baseline yet. A first round can use small, consented observation sessions. Development replays and repeated refreshes are excluded from user outcomes.

| Question | Proposed event or definition | Decision it informs |
| --- | --- | --- |
| Can newcomers begin independently? | First-time visitors who make a successful grab without help, and time to success | Improve the entry flow or the control cues |
| Do people want another attempt? | Voluntary second rounds after a first completion; actual next-day returns | Add content or repair the core experience first |
| Do the characters matter? | Buddy choices and verbatim mentions of a particular friend, linked to the actual choice | Continue investing in character stories and collecting |
| Where does the 3D handoff break? | Preview opens, completed exports and voluntary quote requests counted separately | Improve files, preview guidance or the maker handoff |
| Can a keepsake become a viable offer? | Real inquiries, accepted quotes, payments and on-time acceptance recorded separately | Change the item, price or lead time, or pause transactions |

Keep the denominator and observation cohort. Track inquiry, payment and delivery as separate steps. Small samples help choose the next problem to solve; they do not establish market size or a proven growth effect.

## 06 | Deliver one piece reliably before expanding commerce

The handbook also proposes a small offline keepsake pilot. I would prepare samples and confirm permissions, service effort, pricing and lead times with a creator, a display channel and a maker before deciding to collect payment.

The workflow needs preview approval, a quote, customer acceptance, production checks and delivery, with an owner and exception handling at every step. Contribution per item needs to account for revisions, materials, production, waste, packaging, channel costs and refunds. Delays or quality problems come before expansion decisions.

**Current status:** The pilot, partner recruitment, pricing and transactions remain proposals. There are no offline sales, brand authorizations or validated revenue. The quote file is a handoff aid, not an order-management system.

## 07 | What carries into 3D creator products

I care about what happens after someone creates a model: bringing it into a playable context, handing it to another tool, and completing a piece they want to show. This is one reason I follow VAST / Tripo.

[Tripo’s official overview](https://www.tripo3d.ai/about-us) connects generation and editing with downstream tools. Its [Bambu Studio guide](https://www.tripo3d.ai/blog/send-models-to-bambu-studio) describes a further handoff into slicing software. This small project gave me direct practice with the boundaries between interaction, preview, export and production.

I also looked at [Tripo × MakerWorld’s Christmas Planets](https://www.tripo3d.ai/creative-lab/christmas-planets): exploration, model submission and physical-print sharing give different participants entry points. My takeaway is to fit the task to the participant’s capability and then observe completion of the next step.

If I later try a generative 3D tool for one character, I would first record successful imports, required adjustments and independent creator completion before deciding whether to continue. **The current models are procedural. This project has no Tripo API integration or partnership with these platforms.**

## 08 | Delivery and verification status

| Artifact or behavior | Status and this round’s checks |
| --- | --- |
| Playable site, bilingual Playbook and demo | Published; linked from this page |
| Grabbing, saved collection, daily challenge, pause and restart | Automated replay passed on the committed version corresponding to the original handbook |
| Mobile English UI and basic interactions | Browser checks passed on that same baseline |
| Keepsake preview, STL and quote brief | Public preview and both downloads rechecked; geometry and dimension checks passed on the baseline |
| Slicing, physical test prints, maker acceptance and fulfillment | Unverified; no completed physical production is claimed |
| Community activity, user returns and commerce | Experiment designs exist; no execution results, retention data or revenue yet |

**Checked on December 15, 2026.** Automated checks ran in an isolated copy of the committed handbook version. They verify specific prototype behaviors and files, not every device or actual player enjoyment. The public game may continue to change.

**Next in sequence:** Observe newcomers making their first grab, run one content or repeat-play experiment that can change a product decision, and validate samples and reliable quotes before taking the keepsake idea into transactions or expansion.

## Try it, then discuss the next step

[Play online](https://prism-crew-one.vercel.app/) · [Watch the gameplay demo](demo.html?lang=en) · [Back to the game Playbook](index.html?lang=en)

Adapted from my product handbook and design journal, retaining public product judgments and validation methods while omitting internal values, strategy parameters and implementation materials. External sources are references for thinking, checked on the date above.
