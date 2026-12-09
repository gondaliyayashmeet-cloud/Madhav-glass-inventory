# Project memory

## Product intent & audience

- Stock/inventory management app for glass products with thickness, color, glass type (Float/Figure), size, brand, and quantity attributes
- Users physically record stock in handwritten "minute books" / "manual books"
- "Print to Manual" feature generates PDFs laid out like handwritten stock book pages for physical printing and backup
- Supports printing to A5 and A4 paper sizes; Print to Manual is on the main Inventory page, not Quick Stock dialog

## Brand personality & voice

- Practical, utility-focused tool for inventory workers
- Explanations are step-by-step and reference real-world workflow (e.g. "like you'd write it at the top of a page")

## Visual design & UX direction

- React + Vite + Tailwind CSS + JSX; Lucide React for icons; `@/` path alias for imports (maps to `src/`)
- Print to Manual buttons appear in Inventory page header next to export button, grouped under "Print to Manual" label
- Responsive header: full labels on laptop/desktop; on phone, labels hide and compact A5/A4 buttons show; `flex-wrap` used
- Manual book PDF layout: portrait, sections headed by thickness/color/glass-type/size; two-column size layout; automatic page flow

## Decisions, constraints & rationale

- No extra UI/icon packages beyond lucide-react unless explicitly requested
- Print to Manual uses currently filtered inventory (search, brand, category, status filters applied)
- Sections print strictly in order; a section only starts a fresh page when it can't fit remaining space
- Oversized sections continue on next page marked "(cont.)" (fixed silent overflow loss)
- Sort order for print grouping fixed: thickness → color → glass type (Float before Figure) → size. Previously size-first sorting interleaved Float/Figure items, breaking sections into mixed groups; glass-type separation requires type-based sorting, not just section headings

## Open questions & assumptions

- Earlier user report "it does not work in this" was diagnosed as the Float/Figure grouping order issue and fixed; not yet confirmed working by the user
- Responsive layout applied via Tailwind classes but not visually confirmed in a real browser
- Print to Manual supports A5 and A4 only; other paper sizes may be requested later
- Assumed two-column size layout is sufficient; may need adjustment if size/brand count grows