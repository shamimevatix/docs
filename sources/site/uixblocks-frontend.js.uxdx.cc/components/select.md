# Source: https://uixblocks-frontend.js.uxdx.cc/components/select

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Select

Browse Select components.

 ⌘K

Pricing

All

Free

Pro

Style

Light

Dark

Both

Sort by

Curated

Popularity

Newest

ID

Reset filters

## 1\. Select Quota Progress

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-quota`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 2\. Select Recommended

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-recommended`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 3\. Select Region Latency

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-region`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 4\. Select Opt Swatch

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-opt-swatch`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 5\. Select Opt Avatar

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-opt-avatar`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 6\. Select Opt Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-opt-icon`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 7\. Select With Groups

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-groups`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 8\. Select With Error

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-error`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 9\. Select Colored Ring

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-colored`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 10\. Select Ghost

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/select-ghost`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  open?: boolean
  onOpenChange?: string
  value?: string
  onValueChange?: string
  disabled?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  value = '',
  onValueChange,
  disabled = false,
  ...alpineProps
} = Astro.props

const defaultXData = `{
  select__open: ${open},
  select__value: '${value}',
  select__selectedItem: null,
  select__isMobile: window.innerWidth < 768,
  select__searchQuery: '',
  select__filteredItems: [],
  select__activeIndex: 0,
  
  init() {
    this.select__init();
  },

  select__init() {
    this.select__updateIsMobile();
    window.addEventListener('resize', () => this.select__updateIsMobile());
    this.select__setupEventListeners();
    this.select__updateFilteredItems();
  },
  
  select__updateIsMobile() {
    this.select__isMobile = window.innerWidth < 768;
  },
  
  select__setupEventListeners() {
    this.select__handleKeyboard();
  },
  
  select__toggle() {
    if (!${disabled}) {
      this.select__open = !this.select__open;
      this.select__dispatchOpenChange();
      if (this.select__open) {
        this.select__activeIndex = 0;
      }
    }
  },

  select__close() {
    this.select__open = false;
    this.select__dispatchOpenChange();
    this.select__searchQuery = '';
    this.select__updateFilteredItems();
  },
  
  select__openSelect() {
    if (!${disabled}) {
      this.select__open = true;
      this.select__dispatchOpenChange();
      this.select__activeIndex = 0;
    }
  },
  
  select__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.select__open)` : ''}
  },

  select__selectItem(value, label) {
    this.select__value = value;
    this.select__selectedItem = { value, label };
    this.select__close();
    this.select__dispatchValueChange();
  },
  
  select__dispatchValueChange() {
    ${onValueChange ? `${onValueChange}(this.select__value)` : ''}
  },

  select__isOpen() {
    return this.select__open;
  },
  
  select__getValue() {
    return this.select__value;
  },
  
  select__getSelectedItem() {
    return this.select__selectedItem;
  },
  
  select__handleKeyboard() {
    this.$watch('select__open', (isOpen) => {
      if (isOpen) {
        this.select__activeIndex = 0;
      }
    });
  },
  
  select__updateFilteredItems() {
    // This will be populated by SelectItem components
    this.select__filteredItems = this.select__items || [];
  },
  
  select__setActiveIndex(index) {
    this.select__activeIndex = index;
  },
  
  select__getActiveIndex() {
    return this.select__activeIndex;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="select__close()"
  @click.outside="select__close()"
  data-slot="select"
  class={cn('group/select relative', className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  position?: 'popper' | 'item-aligned'
  [key: string]: any
}

const { class: className, position = 'popper', ...alpineProps } = Astro.props

const positionClasses = {
  popper:
    'absolute z-50 w-full min-w-[8rem] overflow-hidden rounded-md border bg-popover text-popover-foreground shadow-md',
  'item-aligned': 'relative w-full',
}
---

<div
  x-data={`{
    select__position: '${position}',
 
  }`}
  x-show="select__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
  data-slot="select-content"
  class={cn(positionClasses[position], className)}
  role="listbox"
  x-bind:style="select__position === 'popper' ? {
    position: 'absolute',
    top: '100%',
    left: '0',
    marginTop: '4px'
  } : {}"
  {...alpineProps}
>
  <div class="p-1">
    <slot />
  </div>
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div data-slot="select-group" class={cn('', className)} role="group" {...alpineProps}>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check } from '@lucide/astro'

interface Props {
  class?: string
  value: string
  disabled?: boolean
  [key: string]: any
}

const { class: className, value, disabled = false, ...alpineProps } = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '',
    itemDisabled: ${disabled},
    itemGlobalIndex: -1,
    
    init() {
      this.itemLabel = this.$el.textContent.trim();
      this.select__registerItem(this.itemValue, this.itemLabel, this.itemDisabled);
      this.calculateGlobalIndex();
    },
    
    calculateGlobalIndex() {
      // Find the select content container
      const selectContent = this.$el.closest('[data-slot="select-content"]');
      if (selectContent) {
        // Get all select items within the content
        const allItems = Array.from(selectContent.querySelectorAll('[data-slot="select-item"]'));
        this.itemGlobalIndex = allItems.indexOf(this.$el);
      }
    },
    
    select__registerItem(value, label, disabled) {
      if (!this.select__items) this.select__items = [];
      this.select__items.push({ value, label, disabled });
      this.select__updateFilteredItems();
    }
  }`}
  x-on:click="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:keydown.enter.prevent="!itemDisabled && select__selectItem(itemValue, itemLabel)"
  x-on:mouseenter="select__setActiveIndex(itemGlobalIndex)"
  x-bind:class="{ 
    'select__active': select__getActiveIndex() === itemGlobalIndex,
    'select__selected': select__getValue() === itemValue,
    'select__disabled': itemDisabled
  }"
  x-bind:data-state="select__getValue() === itemValue ? 'checked' : 'unchecked'"
  x-bind:data-highlighted="select__getActiveIndex() === itemGlobalIndex ? 'true' : 'false'"
  data-slot="select-item"
  class={cn(
    'relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 data-[highlighted=true]:bg-accent data-[highlighted=true]:text-accent-foreground',
    className
  )}
  role="option"
  :aria-selected="select__getValue() === itemValue"
  :disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <span class="absolute left-2 flex h-3.5 w-3.5 items-center justify-center">
    <Check class="h-4 w-4" x-show="select__getValue() === itemValue" />
  </span>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-label"
  class={cn('py-1.5 pl-8 pr-2 text-sm font-semibold', className)}
  role="presentation"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="select-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  asChild?: boolean
  placeholder?: string
  [key: string]: any
}

const {
  class: className,
  disabled = false,
  asChild = false,
  placeholder = 'Select an option',
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      x-bind:disabled={`${disabled}`}
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="select__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'select__toggle()',
        'x-on:keydown.enter.prevent': 'select__toggle()',
        'x-on:keydown.arrow-down.prevent': 'select__openSelect()',
        'x-on:keydown.arrow-up.prevent': 'select__openSelect()',
      }}
      x-bind:aria-expanded="select__isOpen()"
      x-bind:data-state="select__isOpen() ? 'open' : 'closed'"
      data-slot="select-trigger"
      class={cn(
        'flex h-10 w-full items-center justify-between rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 data-[state=open]:border-ring data-[state=open]:ring-2 data-[state=open]:ring-ring cursor-pointer',
        className
      )}
      disabled={disabled}
      type="button"
      aria-haspopup="listbox"
      {...alpineProps}
    >
      <span
        x-text={`select__selectedItem?.label || select__value || '${placeholder}'`}
        class="truncate"
      />
      <ChevronDown
        class="h-4 w-4 opacity-50 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': select__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

Loading more…

## Select: Build Dynamic, Interactive Collapsible Content

The Select is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Select?

The Select is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Select?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Select comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Select in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Select?

UIXBlocks ships production-ready, copy-paste components built on Astro, Tailwind CSS, and Alpine.js — designed to drop into any project without a runtime dependency.

Does UIXBlocks include new features and updates?

Yes — components and blocks are continuously updated. Pull the latest with the CLI: \`npx uixblocks@latest add <name>\`.

Why are there multiple versions of the Figma UI kit?

Different tiers cover different use cases: a free starter, a Pro kit with extended primitives, and an enterprise kit with full access and priority support.

Is dark mode supported?

Yes. All components support dark mode out of the box using Tailwind CSS and semantic color tokens.

What tech stack does UIXBlocks use?

Astro, React 19 (server-only), Tailwind CSS v4, and Alpine.js for client-side interactivity. The backend is PayloadCMS.

## Installation

Terminal

`npx uixblocks@latest add select`

Terminal

`pnpm dlx uixblocks@latest add select`

Terminal

`yarn dlx uixblocks@latest add select`