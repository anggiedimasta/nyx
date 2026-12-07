# PrimeVue → shadcn-vue Component Mapping

Based on actual usage in medusa codebase (4,692 files).

## Usage frequency

| PrimeVue component | Usage count | shadcn-vue equivalent | Migration effort |
|---|---|---|---|
| Skeleton | 689 | Skeleton | Low (direct mapping) |
| Card | 305 | Card | Low |
| Checkbox | 209 | Checkbox | Low |
| OverlayPanel | 169 | Popover / Dialog | Medium |
| Dialog | 136 | Dialog | Low |
| Tooltip | 122 | Tooltip | Low |
| Chip | 117 | Badge | Low |
| Button | 61 | Button | Low |
| Breadcrumb | 52 | Breadcrumb | Low |
| RadioButton | 46 | RadioGroup | Low |
| Accordion | 37 | Accordion | Low |
| Image | 33 | (native img) | Low |
| Dropdown | 30 | Select / Combobox | Medium |
| ProgressBar | 11 | Progress | Low |
| Sidebar | 10 | Sheet | Low |
| Timeline | 5 | (custom) | Medium |
| Calendar | 5 | (date picker lib) | High |
| Toast | 4 | Toast (sonner) | Low |
| Message | 4 | Alert | Low |
| Column | 3 | (table col) | Low |
| Tree | 2 | (custom) | High |
| Editor | 2 | (rich text lib) | High |
| Badge | 2 | Badge | Low |
| Slider | 1 | Slider | Low |
| Menu | 1 | DropdownMenu | Low |
| DataTable | 93 | Table (TanStack) | High |
| DataView | ? | (custom) | High |

## Migration priority

### Phase 1 — Low effort, high usage (do first)
- Skeleton, Card, Checkbox, Dialog, Tooltip, Chip, Button, Breadcrumb, RadioButton, Accordion, Image, ProgressBar, Toast, Message, Badge, Slider, Menu, Column

### Phase 2 — Medium effort (do when touching component)
- OverlayPanel → Popover/Dialog
- Dropdown → Select/Combobox
- Timeline → custom
- Sidebar → Sheet

### Phase 3 — High effort (defer or keep PrimeVue)
- DataTable → TanStack Table (complex, many features)
- Calendar → date picker library
- Tree → custom
- Editor → rich text library (TipTap)
- DataView → custom

## Recommendation

Don't migrate all at once. Only migrate components when:
1. The component's module is being modernized
2. The component needs significant changes
3. A shadcn-vue equivalent exists and is better

Keep PrimeVue for complex components (DataTable, Tree, Calendar, Editor) until a clear replacement exists.
