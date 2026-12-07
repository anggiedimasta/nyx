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

## Component characteristics (not plug-and-play)

### Button
- **PrimeVue:** `<Button label="Save" icon="pi pi-check" @click="save" />` — props for label, icon, severity, size, loading
- **shadcn-vue:** `<Button @click="save">Save</Button>` — children for content, no icon prop (use Lucide icon component)
- **Migration:** Move `label` to slot content. Replace `icon="pi pi-check"` with `<CheckIcon />` inside button. Replace `severity="danger"` with `variant="destructive"`.

### Dialog
- **PrimeVue:** `<Dialog v-model:visible="show" header="Title" :modal="true">` — visible prop, header prop, modal prop
- **shadcn-vue:** `<Dialog v-model:open="show"><DialogContent><DialogHeader><DialogTitle>Title</DialogTitle></DialogHeader>...</DialogContent></Dialog>` — open prop, compound components
- **Migration:** `v-model:visible` → `v-model:open`. `header` prop → `DialogTitle` component. Modal is default in shadcn.

### Dropdown / Select
- **PrimeVue:** `<Dropdown v-model="selected" :options="items" optionLabel="name" optionValue="id" />` — options prop, optionLabel/optionValue
- **shadcn-vue:** `<Select v-model="selected"><SelectTrigger><SelectValue /></SelectTrigger><SelectContent><SelectItem v-for="item in items" :value="item.id">{{ item.name }}</SelectItem></SelectContent></Select>` — compound, manual option rendering
- **Migration:** Move from prop-based options to slot-based. More verbose but more flexible.

### DataTable
- **PrimeVue:** `<DataTable :value="data" :paginator="true" :rows="10" sortable removableSort>` — built-in pagination, sorting, filtering
- **shadcn-vue:** No built-in table. Use TanStack Table + shadcn Table primitives. Pagination, sorting, filtering are manual.
- **Migration:** High effort. Requires rewriting table logic with TanStack Table. Consider keeping PrimeVue DataTable until a full table rewrite is justified.

### OverlayPanel
- **PrimeVue:** `<OverlayPanel ref="op" :dismissable="true">` + `op.toggle(event)` — ref-based, toggle method
- **shadcn-vue:** `<Popover><PopoverTrigger>...</PopoverTrigger><PopoverContent>...</PopoverContent></Popover>` — compound, declarative
- **Migration:** Replace ref-based toggle with declarative trigger/content. Significant refactor of calling code.

### Calendar (Date Picker)
- **PrimeVue:** `<Calendar v-model="date" dateFormat="dd/mm/yy" :showIcon="true" />` — built-in date picker with formatting
- **shadcn-vue:** No built-in date picker. Use `vue-datepicker` or `@internationalized/date` + custom component
- **Migration:** High effort. Need to find a compatible date picker library. Consider keeping PrimeVue Calendar.

### Toast
- **PrimeVue:** `this.$toast.add({ severity: 'success', summary: 'Done', detail: 'Saved', life: 3000 })` — service-based, global
- **shadcn-vue:** Uses `sonner` — `toast.success('Saved')` or `toast('Done', { description: 'Saved' })`
- **Migration:** Replace `$toast.add({...})` with `toast.success(...)` / `toast.error(...)`. Simpler API.

### Checkbox
- **PrimeVue:** `<Checkbox v-model="checked" :binary="true" />` — binary prop for boolean
- **shadcn-vue:** `<Checkbox v-model:checked="checked" />` — checked prop
- **Migration:** `v-model` → `v-model:checked`. Remove `:binary="true"` (default behavior).

### Dropdown (Filter/Search)
- **PrimeVue:** `<Dropdown :filter="true" filterPlaceholder="Search..." />` — built-in filter
- **shadcn-vue Select:** No built-in filter. Use Combobox with command palette pattern.
- **Migration:** For simple selects, use Select. For searchable, use Combobox (more complex).

### Tooltip
- **PrimeVue:** `<Tooltip target=".my-el" content="Help text" />` or `v-tooltip="'text'"` directive
- **shadcn-vue:** `<Tooltip><TooltipTrigger>...</TooltipTrigger><TooltipContent>Help text</TooltipContent></Tooltip>` — compound
- **Migration:** Replace directive with compound component. More verbose.

### Accordion
- **PrimeVue:** `<Accordion><AccordionTab header="Title">content</AccordionTab></Accordion>` — header prop
- **shadcn-vue:** `<Accordion type="single" collapsible><AccordionItem value="1"><AccordionTrigger>Title</AccordionTrigger><AccordionContent>content</AccordionContent></AccordionItem></Accordion>` — compound, needs value
- **Migration:** Move header to AccordionTrigger. Add value prop to AccordionItem.

### Sidebar (Sheet)
- **PrimeVue:** `<Sidebar v-model:visible="show" position="right">` — visible prop, position prop
- **shadcn-vue:** `<Sheet v-model:open="show"><SheetContent side="right">...</SheetContent></Sheet>` — open prop, side prop
- **Migration:** `v-model:visible` → `v-model:open`. `position` → `side`.

### Chip
- **PrimeVue:** `<Chip label="Tag" removable @remove="remove" />` — label prop, removable prop
- **shadcn-vue:** `<Badge>Tag</Badge>` — no removable. Need custom component or Button with X icon.
- **Migration:** Badge for display. For removable, wrap in a Button with close icon.

### Breadcrumb
- **PrimeVue:** `<Breadcrumb :home="home" :model="items" />` — model prop (array of {label, to})
- **shadcn-vue:** `<Breadcrumb><BreadcrumbList><BreadcrumbItem><BreadcrumbLink>Home</BreadcrumbLink></BreadcrumbItem>...</BreadcrumbList></Breadcrumb>` — compound, manual rendering
- **Migration:** Move from prop-based to slot-based. More verbose.

### Timeline
- **PrimeVue:** `<Timeline :value="events" align="alternate" />` — value prop, align prop, content slot
- **shadcn-vue:** No equivalent. Build custom component.
- **Migration:** High effort. Keep PrimeVue Timeline or build custom.

### Tree
- **PrimeVue:** `<Tree :value="nodes" selectionMode="single" />` — value prop, selection mode
- **shadcn-vue:** No equivalent. Build custom or use a tree library.
- **Migration:** High effort. Keep PrimeVue Tree.

### Editor (Rich Text)
- **PrimeVue:** `<Editor v-model="content" editorStyle="height: 320px" />` — built-in rich text editor
- **shadcn-vue:** No equivalent. Use TipTap or Quill.
- **Migration:** High effort. Need to choose and integrate a rich text library.

### DataTable
- **PrimeVue:** `<DataTable :value="data" :paginator="true" :rows="10" sortable removableSort filter>` — all built-in
- **shadcn-vue:** No built-in. Use TanStack Table + shadcn Table primitives. Pagination, sorting, filtering are manual.
- **Migration:** Very high effort. Consider keeping PrimeVue DataTable until a full rewrite is justified.

## Summary

| Effort | Components | Count |
|--------|-----------|-------|
| Low (direct mapping) | Skeleton, Card, Checkbox, Dialog, Tooltip, Chip→Badge, Button, Breadcrumb, RadioButton, Accordion, Image, ProgressBar, Toast, Message, Badge, Slider, Menu, Column | ~18 |
| Medium (prop→slot refactor) | OverlayPanel, Dropdown, Calendar, Sidebar, Chip (removable), Timeline | ~6 |
| High (keep PrimeVue or custom) | DataTable, Tree, Editor, DataView | ~4 |

**Recommendation:** Migrate low-effort components first. Keep PrimeVue for high-effort components until a clear replacement exists. Don't migrate a component unless its module is being modernized.
