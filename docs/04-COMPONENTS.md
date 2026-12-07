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

## Detailed prop & event mapping

### Button

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `label` | children (slot) | Move to slot content |
| `icon` | `<Icon />` child | Use Lucide icon component |
| `severity` | `variant` | danger→destructive, success→default, info→secondary |
| `size` | `size` | sm/md/lg (same) |
| `loading` | `disabled` + spinner | Add `<Loader2 />` manually |
| `disabled` | `disabled` | Same |
| `outlined` | `variant="outline"` | |
| `text` | `variant="ghost"` | |
| `rounded` | `class="rounded-full"` | |
| `@click` | `@click` | Same |
| `type` | `type` | Same (button/submit/reset) |

### Dialog

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `v-model:visible` | `v-model:open` | Different prop name |
| `header` | `<DialogTitle>` | Compound component |
| `modal` | default (always modal) | No prop needed |
| `closable` | `<DialogClose>` | Show/hide close button |
| `maximizable` | (custom) | Not built-in |
| `position` | (custom CSS) | Use CSS positioning |
| `@hide` | `@update:open` | Listen to open change |
| `@show` | `@update:open` | Listen to open change |
| `draggable` | (none) | Not supported |
| `resizable` | (none) | Not supported |

### Checkbox

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `v-model` | `v-model:checked` | Different prop name |
| `binary` | (default) | No prop needed (always boolean) |
| `value` | `value` | For array binding |
| `disabled` | `disabled` | Same |
| `indeterminate` | `indeterminate` | Same |
| `@change` | `@update:checked` | Different event name |

### Dropdown / Select

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `v-model` | `v-model` | Same |
| `options` | `<SelectItem>` slots | Manual rendering |
| `optionLabel` | slot content | Manual |
| `optionValue` | `:value` on SelectItem | Manual |
| `placeholder` | `<SelectValue placeholder="..." />` | |
| `filter` | (none built-in) | Use Combobox for searchable |
| `disabled` | `disabled` | Same |
| `editable` | (none) | Not supported |
| `showClear` | (custom) | Add clear button manually |
| `@change` | `@update:modelValue` | Different event |

### Tooltip

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `target` | `<TooltipTrigger>` | Wrap target element |
| `content` | `<TooltipContent>` | Slot content |
| `position` | `side` | top/bottom/left/right |
| `showDelay` | (none) | Not built-in |
| `hideDelay` | (none) | Not built-in |
| `autoHide` | (none) | Not supported |
| `disabled` | (none) | Conditionally render |
| `v-tooltip` directive | compound component | Replace directive with component |

### Accordion

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `header` (on AccordionTab) | `<AccordionTrigger>` | Move to trigger |
| `:activeIndex` | `v-model` | Different prop |
| `multiple` | `type="multiple"` | Prop value change |
| `@tab-change` | `@update:modelValue` | Different event |
| `@tab-close` | (none) | Not supported |
| `lazy` | (none) | Not supported (render all) |

### Sidebar / Sheet

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `v-model:visible` | `v-model:open` | Different prop name |
| `position` | `side` | left/right/top/bottom |
| `modal` | (default) | Always modal |
| `dismissible` | (default) | Always dismissible |
| `showCloseIcon` | (default) | Always shown |
| `@hide` | `@update:open` | Different event |
| `@show` | `@update:open` | Different event |
| `fullScreen` | (custom CSS) | Use CSS |
| `blockScroll` | (default) | Always blocks scroll |

### Toast

| PrimeVue | shadcn-vue (sonner) | Notes |
|----------|---------------------|-------|
| `$toast.add({severity, summary, detail, life})` | `toast.success(detail)` or `toast.error(detail)` | Simpler API |
| `severity: 'success'` | `toast.success()` | Method name |
| `severity: 'error'` | `toast.error()` | Method name |
| `severity: 'warn'` | `toast.warning()` | Method name |
| `severity: 'info'` | `toast.info()` | Method name |
| `summary` | first arg | `toast(summary, { description: detail })` |
| `detail` | `description` option | |
| `life` | `duration` option | Milliseconds |
| `position` | `<Toaster position="..." />` | Set on Toaster component |

### Chip / Badge

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `label` | children (slot) | Move to slot |
| `icon` | `<Icon />` child | Lucide icon |
| `removable` | (custom) | Wrap in Button with X icon |
| `@remove` | `@click` on close button | Manual |
| `image` | `<img>` in slot | Manual |

### Breadcrumb

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `:home` | manual `<BreadcrumbItem>` | Render home manually |
| `:model` | manual `<BreadcrumbItem>` per item | Render items manually |
| `separator` | `<BreadcrumbSeparator>` | Component |

### ProgressBar

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `value` | `:model-value` | Different prop name |
| `mode` | (none) | Always determinate |
| `showValue` | (none) | Always shows value |
| `unit` | (custom) | Append unit manually |

### OverlayPanel

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `ref="op"` + `op.toggle(event)` | `<Popover>` compound | Declarative trigger |
| `dismissable` | (default) | Always dismissible |
| `showCloseIcon` | (default) | Always shown |
| `@hide` | `@update:open` | Different event |
| `@show` | `@update:open` | Different event |

### Skeleton

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `width` | `class="w-[...]"` | Use Tailwind width |
| `height` | `class="h-[...]"` | Use Tailwind height |
| `shape` | `class="rounded-full"` | Use Tailwind |
| `animation` | (none) | Always animated |

### Calendar

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `v-model` | (date picker lib) | No native equivalent |
| `dateFormat` | (date picker lib) | Library-specific |
| `showIcon` | (custom) | Add icon manually |
| `selectionMode` | (date picker lib) | Library-specific |
| `minDate` / `maxDate` | (date picker lib) | Library-specific |

### Dropdown → Select/Combobox

| PrimeVue | shadcn-vue | Notes |
|----------|------------|-------|
| `options` | `<SelectItem>` slots | Manual rendering |
| `optionLabel` | slot content | Manual |
| `optionValue` | `:value` | Manual |
| `filter` | (Combobox only) | Use Combobox for searchable |
| `filterPlaceholder` | (Combobox only) | |
| `editable` | (none) | Not supported |
| `showClear` | (custom) | Add clear button |
| `virtualScroller` | (none) | Not supported |
| `@change` | `@update:modelValue` | Different event |

### DataTable

| PrimeVue | shadcn-vue (TanStack) | Notes |
|----------|----------------------|-------|
| `:value` | `:data` | Different prop name |
| `:paginator` | manual | Build pagination UI |
| `:rows` | manual | Set page size |
| `sortable` | column def | `enableSorting: true` |
| `removableSort` | column def | `enableSortingRemoval: true` |
| `filter` | column def | `enableColumnFilter: true` |
| `:selection` | `v-model:rowSelection` | Different prop |
| `selectionMode` | column def | `enableRowSelection` |
| `@row-click` | `@row-click` | Same |
| `@page` | (manual) | Handle in pagination component |
| `@sort` | (manual) | Handle in table component |
| `lazy` | (manual) | Server-side pagination |
| `scrollable` | (custom CSS) | Use CSS overflow |
| `frozenColumns` | (none) | Not supported |
| `exportFunction` | (manual) | Build export yourself |

## Full component inventory (medusa custom + PrimeVue)

Medusa has its own component library (Lp*, *V suffix = newer version). These are NOT PrimeVue but need mapping too.

### Core UI primitives (used 100+ times)

| Component | Usage | Maps to | Notes |
|-----------|-------|---------|-------|
| DataWrapper | 2,506 | (layout wrapper) | Custom container, keep as-is or replace with standard div |
| LpButton | 708 | shadcn Button | Medusa's own button, already custom |
| Skeleton | 688 | shadcn Skeleton | Direct mapping |
| Icons | 664 | Lucide icons | Replace with Lucide |
| Modal | 389 | shadcn Dialog | Medusa's modal wrapper |
| Title | 355 | (typography) | Custom title component, use h1/h2 + Tailwind |
| LpInput | 325 | shadcn Input | Medusa's own input |
| TableV | 272 | TanStack Table | Newer table version, migrate to TanStack |
| SelectSearch | 247 | shadcn Combobox | Searchable select |
| Card | 238 | shadcn Card | Direct mapping |
| Select | 215 | shadcn Select | Direct mapping |
| ErrorMessage | 201 | (form error) | Custom, use shadcn FormMessage |
| CustomDropdown | 184 | shadcn DropdownMenu | Medusa's dropdown |
| Checkbox | 179 | shadcn Checkbox | Direct mapping |
| EmptyState | 171 | (custom) | Keep as-is, just restyle |
| OverlayPanel | 169 | shadcn Popover | Direct mapping |
| DetailLayout | 141 | (layout) | Keep as-is, restyle |
| Search | 136 | (input + icon) | Use shadcn Input + Lucide Search |
| Dialog | 112 | shadcn Dialog | Direct mapping |
| Chips | 86 | shadcn Badge/Tag | Direct mapping |
| Header | 84 | (layout) | Keep as-is |
| Tooltip | 83 | shadcn Tooltip | Direct mapping |
| MultipleSelectSearch | 74 | shadcn Combobox (multi) | Multi-select combobox |
| ModalV | 72 | shadcn Dialog | Newer modal version |
| Function | 61 | (utility) | Not a UI component |
| DatePicker | 53 | (date picker lib) | Use vue-datepicker or similar |
| Breadcrumb | 51 | shadcn Breadcrumb | Direct mapping |
| Pagination | 48 | shadcn Pagination | Direct mapping |
| RadioButton | 46 | shadcn RadioGroup | Direct mapping |
| PageDetailLazyLoad | 43 | (utility) | Keep as-is |
| DetailStatusSection | 43 | (custom) | Keep as-is |
| TooltipV | 39 | shadcn Tooltip | Newer tooltip version |
| SelectSearchV | 39 | shadcn Combobox | Newer select search version |
| Toggle | 38 | shadcn Switch | Direct mapping |
| PaginationV | 32 | shadcn Pagination | Newer pagination version |
| TimeRangePicker | 31 | (date picker lib) | Keep or replace |
| ChipsV | 31 | shadcn Badge | Newer chips version |
| CheckboxV | 30 | shadcn Checkbox | Newer checkbox version |
| UploadImageTiny | 29 | (custom) | Keep as-is |
| Notification | 29 | shadcn Toast (sonner) | Direct mapping |
| Datepicker | 29 | (date picker lib) | Keep or replace |
| Accordion | 29 | shadcn Accordion | Direct mapping |
| Tabs | 28 | shadcn Tabs | Direct mapping |
| DatePickerV | 27 | (date picker lib) | Newer date picker |
| AdvancedFilter | 27 | (custom) | Keep as-is |
| ToggleV | 18 | shadcn Switch | Newer toggle version |
| EmptyList | 18 | (custom) | Keep as-is |
| Pill | 13 | shadcn Badge | Direct mapping |
| PillOverlay | 12 | shadcn Popover | Direct mapping |
| Footer | 12 | (layout) | Keep as-is |
| ProgressBar | 11 | shadcn Progress | Direct mapping |
| Tabs | 28 | shadcn Tabs | Direct mapping |

### The "V" suffix pattern

Medusa has many components with a "V" suffix (ModalV, SelectSearchV, TooltipV, etc.). These are **newer versions** of the same component. This is a migration opportunity:

1. **V-suffix components** are already the "new" version — migrate these first
2. **Non-V components** are the "old" version — migrate when the module is touched
3. **Don't migrate both** — pick one (prefer V) and delete the other

This alone could reduce the component count by 30-40%.

### Total component count

- 95 components used 10+ times
- 1,495 unique component tags total (includes HTML elements like div, span, template)
- ~80 actual UI components (excluding layout/utility components)
- ~20 PrimeVue components
- ~60 medusa custom components (Lp*, *V, etc.)
