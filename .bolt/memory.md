# Project memory

## Product intent & audience

- Stock/inventory management app for glass products with thickness, color, glass type (Float/Figure), size, brand, and quantity attributes
- Users physically record stock in handwritten "minute books" / "manual books"; Print to Manual generates PDFs laid out like handwritten stock book pages for printing/backup
- New "Blank" print option (A5 Blank / A4 Blank) prints product + size pages with empty stock boxes for pencil-based manual stock keeping; alongside the original filled A5/A4 print
- User is digitizing their physical handwritten Float glass index (photos of book pages); Figure glass index not yet sent — keep Float and Figure data separate

## Brand personality & voice

- Practical, utility-focused tool for inventory workers
- Explanations are step-by-step and reference real-world workflow (e.g. "like you'd write it at the top of a page")
- User communicates partly in Gujarati; ask for clarification rather than guessing unreadable handwritten labels

## Visual design & UX direction

- React + Vite + Tailwind CSS + JSX; Lucide React for icons; `@/` path alias (maps to `src/`)
- Print to Manual buttons in Inventory page header next to export button, grouped under "Print to Manual" label: filled A5/A4 plus A5 Blank / A4 Blank
- Responsive header: full labels on desktop; compact buttons on phone; `flex-wrap` used
- Manual book PDF: portrait, sections headed by thickness/color/glass-type/size; two-column size layout; automatic page flow

## Decisions, constraints & rationale

- No extra UI/icon packages beyond lucide-react unless requested
- Print to Manual uses currently filtered inventory (search, brand, category, status)
- Sections print in order; a section starts a fresh page only when it can't fit remaining space; oversized sections continue marked "(cont.)"
- Print grouping sort fixed: thickness → color → glass type (Float before Figure) → size; type-based sorting needed so Float/Figure don't interleave
- Glass terminology from user's index photos: first number = thickness in mm; "T" = tinted; "vanve" (Gujarati) = reflective; reflective grey treated as black; "Clear" = clear glass; right-hand number in index = manual-book page number
- User-confirmed index interpretations: 3–4mm black tinted grey = black; 7–8mm "T" = tinted; 13 = 3.5mm brown tinted (3/5 = 3.5); 20 = 3.5mm black reflective; 25 = 5mm light gold; 26 = 3.5mm blue reflective; 33 = 5mm green reflective and black mirror; page 34 = empty/none
- Unreadable handwritten index labels are flagged to the user for confirmation, not guessed
- Blank printout shares layout/brand columns with filled version; only stock boxes are empty

## Open questions & assumptions

- Blank printout layout not yet confirmed: user asked if a different layout (wider rows, more writing space) is preferred — awaiting answer
- Earlier Float/Figure grouping fix not explicitly re-confirmed
- Handwritten index labels on pages 3–7, 13–19, 20–25, 26–33, and 34 previously flagged; most now confirmed by user above
- Figure glass index not yet provided; await it before building Figure sections
- Responsive layout not visually confirmed in a real browser
- A5/A4 only; other paper sizes may be requested