# Project memory

## Product intent & audience

- Stock/inventory management app for glass products with thickness, color, glass type (Float/Figure), size, brand, and quantity attributes
- Users physically record stock in handwritten "minute books"; Print to Manual generates PDFs laid out like handwritten stock book pages; includes filled A5/A4 and Blank A5/A4 (empty stock boxes for pencil-based keeping)
- User is digitizing their physical handwritten Float glass index; Figure glass index not yet sent — keep Float and Figure data separate

## Brand personality & voice

- Practical, utility-focused tool for inventory workers
- Explanations are step-by-step and reference real-world workflow
- User communicates partly in Gujarati; ask for clarification rather than guessing unreadable handwritten labels

## Visual design & UX direction

- React + Vite + Tailwind CSS + JSX; Lucide React for icons; `@/` path alias
- Print to Manual buttons in Inventory page header, grouped under "Print to Manual" label: filled A5/A4 plus A5 Blank / A4 Blank
- Responsive header: full labels on desktop, compact buttons on phone, `flex-wrap`
- Manual book PDF: portrait; two-column size layout; automatic page flow
- Each page section has a thickness headline (e.g. "3mm Clear"); size rows show only the size (no "4mm ·" prefix — the headline conveys thickness)

## Decisions, constraints & rationale

- No extra UI/icon packages beyond lucide-react unless requested
- Print to Manual uses currently filtered inventory (search, brand, category, status)
- Print sort order (user-corrected): color first, then thickness — Clear 3→12mm, then Black Tinted, then Brown, then Blue
- **Page-fill rule (user-corrected, latest version):** within one color, each thickness starts with its own headline. A second thickness headline may follow on the same page if space remains — **max two thickness headlines per page, never three**. If a thickness doesn't fit, it continues on the next page marked "(cont.)". Leftover space after the second headline stays empty; the third thickness starts a fresh page
- **Colors never mix:** after the last thickness of a color (e.g. 12mm Clear), the page ends even if space remains; next color starts fresh with its own two-per-page headlines. Applies to filled and blank versions alike
- Inventory page grouping matches print: one group per color, all thicknesses together
- Figure/pattern glass is a separate section at the end, after plain float glass; pattern items identified by names containing Bajri, Bindi, Karishma, Tameto, Victor, Fluted; sorted by color then thickness within their own section; headings marked "Figure"
- Blank printout shares layout/brand columns with filled version; only stock boxes are empty
- Glass terminology: first number = thickness mm; "T" = tinted; "vanve" (Gujarati) = reflective; reflective grey treated as black; "Clear" = clear glass; right-hand index number = manual-book page number
- User-confirmed index interpretations: 3–4mm black tinted grey = black; 7–8mm "T" = tinted; 13 = 3.5mm brown tinted; 20 = 3.5mm black reflective; 25 = 5mm light gold; 26 = 3.5mm blue reflective; 33 = 5mm green reflective and black mirror; page 34 = empty
- Unreadable handwritten index labels are flagged to the user for confirmation, not guessed
- Note: user may repeat/fragment instructions when a fix isn't right; re-confirm the rule interpretation and state the corrected rule plainly before rebuilding (this is how the two-headline rule was resolved)

## Open questions & assumptions

- Awaiting user's confirmation of the two-headlines-per-page rule before rebuilding
- "(cont.)" behavior for oversized thickness sections assumed acceptable — confirm
- Possible pattern-glass item names not in the known list may be mis-sorted — user will report exact names
- Blank printout layout (wider rows / more writing space) preference still unconfirmed
- Figure glass index not yet provided; await before building Figure data sections
- Responsive layout not visually confirmed in a real browser
- A5/A4 only; other paper sizes may be requested
- Type checker flags a pre-existing issue in Transactions page, unrelated to print grouping