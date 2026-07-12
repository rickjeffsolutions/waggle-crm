# WaggleCRM — Compliance Notes (Internal, Not Legal Advice)

**last updated**: sometime in June? check git blame. Renata touched this last I think.

---

## Organic Certification Adjacency Rules

ok so this is the thing that bites EVERYONE. if your apiary is within a certain radius of non-organic land use, you cannot certify the honey as organic even if YOUR operation is spotless. the bees don't care about property lines. they fly like 2-3 miles and the certifiers know this.

current working rules we've had to implement (per client screaming):

- **NOP (National Organic Program)** — no hard radius defined in federal regs as of 2024, which is insane. the certifier decides. some accept 2 miles, some want 5. we default to flagging anything within 3 miles of known conventional ag. see `TICKET-8812` for the argument about this.
- **CCOF** — they use a "flight range analysis" which is basically vibes + a map. we've been feeding this into the location module but Marcus hasn't finished the polygon overlay stuff yet. blocked since April 8.
- **Oregon Tilth / OTCO** — actually the strictest. they want a full forage area declaration annually. if you move hives you have to re-certify. this broke three of our Pacific Northwest clients last spring and Renata had to do a lot of damage control.

TODO: check whether EU organic regs (834/2007 or the newer 2018/848) matter for any of our export-adjacent clients. pretty sure Kowalczyk Apiaries ships to Germany but I haven't confirmed. ask Dmitri.

> ⚠️ none of this is legal advice. if a client asks, point them to their certifier. we just track the flags, we don't interpret them.

---

## Pesticide Liability Windows

this section was basically written at 3am after a client called crying because their neighbor sprayed and they lost two hives during a supposed "notification window." so here we go.

### Federal Baseline (EPA / FIFRA)

EPA requires pesticide labels to include bee hazard language since 2013 rule updates. but enforcement is... not really a thing at the federal level. it's almost entirely state-driven. the label is law but nobody's watching.

**the standard notification window** most states use: 24-72 hours pre-application notice to registered apiaries within X distance. the X varies. the hours vary. it's a patchwork nightmare.

### States We've Had to Hardcode (and why):

| State | Notice Window | Applicator Registry Required? | Notes |
|-------|--------------|-------------------------------|-------|
| California | 72 hrs | Yes (DPR registry) | strictest. clients complain least because at least there's a system |
| Florida | 24 hrs | No (voluntary) | basically nothing. had a client lose 40 hives, nothing happened |
| Iowa | 48 hrs | No | corn belt hell. flagging radius is basically meaningless here |
| North Dakota | 48 hrs | Yes | canola season is a bloodbath every year |
| Washington | 72 hrs | Yes | good state, reasonable regs |
| Montana | ??? | No | genuinely could not find a clear answer. TICKET-9201 open since February |

> Montana is still TODO. Janna said she'd call the state ag department in March. Janna has not called.

### Liability Window in WaggleCRM

we track "vulnerability windows" per hive record. the logic right now is:

1. if a spray event is logged by a neighboring property (manual entry, we don't have API integration yet — TICKET-9044)
2. and the hive had any activity logged (inspection, harvest, movement) within 5 days pre/post
3. we flag it for the liability report

the 5-day window is made up. it's based on nothing. we should get an actual entomologist to look at this. or at least read the Westcott paper someone left in the shared drive. 

---

## Carniolan Subspecies — Countersigned Waiver Requirements

*Apis mellifera carnica*, for the uninitiated. they're good bees. calm, winter-hardy, great for northern climates. also apparently a bureaucratic nightmare in certain states. who knew.

### Background

some states treat subspecies movement the same as any other bee import/transport. some states have started adding subspecies-specific language because of africanized bee hybridization concerns even though Carniolans are not involved in that in any meaningful way. doesn't matter. the forms exist.

### States That Require Countersigned Waivers for Carniolan Introduction

*(as of when I last checked, which was probably late 2025, don't trust this blindly)*

- **Texas** — requires a separate subspecies declaration on the standard Form 1-14B (apiary import). a licensed apiary inspector has to countersign. not a vet, an apiary inspector. the distinction matters and has caused problems.
- **Arizona** — ADA/AHB mitigation program requires subspecies documentation for ANY Apis mellifera import. Carniolans technically fall under this because AZ does not carve them out. the waiver has to be signed by both the seller AND a receiver-state inspector. fun!
- **Hawaii** — Hawaii is its own universe. they effectively ban most bee imports. if you have a client trying to ship Carniolans to Hawaii, stop them. there's no waiver that fixes this. just no.
- **California** — the CDFA form (PDR-ENF-134 or something, check the actual form number before sending to clients) requires subspecies identification. Carniolans are fine, they just have to be declared. countersignature required from a CA-licensed inspector if crossing from a state on their "elevated scrutiny" list. which changes.

**States we think are fine but haven't verified recently:**
- Minnesota (probably fine, they love Carniolans)
- Wisconsin (fine as of 2024)
- New York — had an issue in 2023 that turned out to be a county-level thing not state, still confusing

> TODO: this whole section needs a proper legal review before we put any of it in client-facing exports. TICKET-9388. assigned to me. I have not done it.

---

## General Notes / Misc

- the USDA APHIS bee import regulations are separate from all of this and we are NOT handling that in v1. international clients are out of scope. tell them to call a specialist.
- "organic-adjacent" is not a legal term. stop putting it in client reports. (#slack: Renata flagged this twice)
- Nuestro cliente en Jalisco preguntó sobre equivalencia con la norma mexicana NMX-FF-106. No tengo idea. Le dije que estamos working on it. No estamos working on it.
- the Washington state registry API (https://agr.wa.gov — not the real endpoint, ask the backend team) was supposed to be integrated by Q2. it is Q3. Marco says "soon."

---

*again: none of this is legal advice. we are a software company. these are notes to help us build accurate flags and reports. if anyone is making actual legal decisions based on this markdown file please call a lawyer immediately.*