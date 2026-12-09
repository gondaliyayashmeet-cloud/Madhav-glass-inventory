# Project memory

## Product intent & audience

- Stock/inventory management app for glass products with thickness, color, glass type (Float/Figure), size, brand, and quantity attributes
- Users physically record stock in handwritten "minute books" / "manual books"; Print to Manual generates PDFs laid out like handwritten stock book pages for printing/backup
- Supports A5 and A4 paper; Print to Manual lives on the main Inventory page, not Quick Stock dialog
- User is digitizing their physical handwritten Float glass index (photos of book pages); Figure glass index not yet sent — keep Float and Figure data separate

## Brand personality & voice

- Practical, utility-focused tool for inventory workers
- Explanations are step-by-step and reference real-world workflow (e.g. "like you'd write it at the top of a page")
- User communicates partly in Gujarati; ask for clarification rather than guessing unreadable handwritten labels

## Visual design & UX direction

- React + Vite + Tailwind CSS + JSX; Lucide React for icons; `@/` path alias (maps to `src/`)
- Print to Manual buttons in Inventory page header next to export button, grouped under "Print to Manual" label
- Responsive header: full labels on desktop; compact A5/A4 buttons on phone; `flex-wrap` used
- Manual book PDF: portrait, sections headed by thickness/color/glass-type/size; two-column size layout; automatic page flow

## Decisions, constraints & rationale

- No extra UI/icon packages beyond lucide-react unless requested
- Print to Manual uses currently filtered inventory (search, brand, category, status)
- Sections print in order; a section starts a fresh page only when it can't fit remaining space; oversized sections continue marked "(cont.)"
- Print grouping sort fixed: thickness → color → glass type (Float before Figure) → size; type-based sorting needed so Float/Figure don't interleave
- Glass terminology from user's index photos: first number = thickness in mm; "T" = tinted; "vanve" (Gujarati) = reflective; reflective grey treated as black; "Clear" = clear glass; right-hand number in index = manual-book page number
- Unreadable handwritten index labels are flagged to the user for confirmation, not guessed

## Open questions & assumptions

- Float/Figure grouping fix not yet confirmed working by user
- Handwritten index labels on pages 3–7, 13–19, 20–25, 26–33, and 34 need user confirmation (Gujarati names faint/similar)
- Figure glass index not yet provided; await it before building Figure sections
- Responsive layout not visually confirmed in a real browser
- A5/A4 only; other paper sizes may be requested
- Two-column size layout assumed sufficient; may need adjustment if size/brand count grows