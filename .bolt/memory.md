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
- Manual book PDF: portrait; size rows on the left, brand columns across the top; automatic page flow
- Size rows show only the size (no thickness prefix — the category/thickness headline conveys it)

## Decisions, constraints & rationale

- No extra UI/icon packages beyond lucide-react unless requested
- Print to Manual uses currently filtered inventory (search, brand, category, status)
- Print hierarchy (latest, user-corrected): category → thickness (ascending) → size. Each item's table: sizes as rows, brands as columns
- Float glass categories come first, in order: Clear, Tinted, Reflective, Backpaint, Aqua Blue. Then Figure: Bajri, Bindi, Fluted, Tameta, Victor, Kasumi, Karishma. Items missing an explicit Float/Figure tag default to Float
- Brand column order: Gold Plus first, then Modi Guard, then remaining brands
- Page-fill rule (latest): a whole thickness table must fit on a page or it starts a new page; no partial splitting of a table across pages. Applies to filled and blank versions alike
- Previous max-two-headlines-per-page rule replaced by the whole-table-per-page rule above
- Inventory page grouping matches print order
- Blank printout shares layout/brand columns with filled version; only stock boxes are empty
- Glass terminology: first number = thickness mm; "T" = tinted; "vanve" (Gujarati) = reflective; reflective grey treated as black; "Clear" = clear glass; right-hand index number = manual-book page number
- User-confirmed index interpretations: 3–4mm black tinted grey = black; 7–8mm "T" = tinted; 13 = 3.5mm brown tinted; 20 = 3.5mm black reflective; 25 = 5mm light gold; 26 = 3.5mm blue reflective; 33 = 5mm green reflective and black mirror; page 34 = empty
- Unreadable handwritten index labels are flagged to the user for confirmation, not guessed
- Note: user may repeat/fragment instructions when a fix isn't right; re-confirm the rule interpretation and state the corrected rule plainly before rebuilding

## Open questions & assumptions

- Whole-thickness-table-per-page rule assumed acceptable as replacement for two-headlines rule — confirm on printed output
- Blank printout layout (wider rows / more writing space) preference still unconfirmed
- Figure glass index not yet provided; Figure section built on name-pattern matching — await real index to verify
- Responsive layout not visually confirmed in a real browser
- A5/A4 only; other paper sizes may be requested
- Type checker flags a pre-existing issue in Transactions page, unrelated to print grouping