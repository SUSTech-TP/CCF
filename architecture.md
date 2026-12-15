# Architecture & Design

## Product
SUSTech Conference Deadlines is a responsive conference deadline tracker for the South China University of Technology community. It mirrors the reference site's information architecture while using a distinct local identity: navy, coral, and warm paper tones.

## Stack
- Vite 8 with a dependency-light vanilla JavaScript front end.
- Static client-side data and interactions for the first release.
- Responsive CSS grid for wall view and semantic table view.
- `public/manus-routes.json` declares the home and table routes.

## Design
### Design Movement
Editorial academic utility with a warm paper surface and utilitarian data labels.

### Core Principles
1. Scan first: the first screen exposes the most actionable deadlines immediately.
2. Editorial hierarchy: serif display headlines meet compact sans-serif metadata.
3. Quiet utility: controls are clear, dense, and never compete with the deadlines.
4. Trust through structure: consistent tags, provenance language, and outbound conference links.

### Color Philosophy
Ink navy provides academic authority, coral marks the next action, mint marks open/healthy states, and parchment keeps the interface approachable instead of sterile.

### Layout Paradigm
A full-width editorial masthead feeds into a narrow control rail and a responsive four-column wall of deadline cards. On small screens the rail becomes a horizontally scrollable strip and the wall collapses to a single reading column.

### Signature Elements
- Coral vertical rule and oversized “OPEN” label in the masthead.
- Tiny mono deadline eyebrow on every card.
- Rounded rating chips and a segmented wall/table view switch.

### Interaction Philosophy
Every control updates the visible dataset immediately and preserves the user's mental model. Search, topic filters, rating filters, sorting, past/submission toggles, view switching, pagination, and timezone selection are client-side and reversible.

### Animation
Use short 160–220ms transitions for controls and cards. Avoid decorative motion; use a subtle card lift on hover and a pulsing live dot beside the countdown heading.

### Typography System
Display: Georgia, Times New Roman, serif. UI and metadata: Inter, ui-sans-serif, system-ui. Mono details: ui-monospace for dates, counters, and labels.

### Brand Essence
A calm, fast deadline radar for researchers who cannot afford to miss a submission window. Personality: precise, welcoming, quietly confident.

### Brand Voice
- Headline: “Open deadlines, without the tab chaos.”
- Microcopy: “Click a row to inspect the venue, then keep moving.”

### Wordmark & Logo
A compact square mark made from three staggered coral bars, suggesting a rising timeline, paired with the CCF Open Deadlines wordmark.

### Signature Brand Color
CCF Coral `#ef6a5b`.
