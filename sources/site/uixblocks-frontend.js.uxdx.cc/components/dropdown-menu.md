# Source: https://uixblocks-frontend.js.uxdx.cc/components/dropdown-menu

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Dropdown Menu

Browse Dropdown Menu components.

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

## 1\. Block Type Selector

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-editor-2`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 2\. Radio Items

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-standard-5`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 3\. Checkbox Items

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-standard-4`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 4\. Profile + Avatar

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-profile-1`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 5\. Profile + Preferences

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-profile-5`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 6\. Account Switcher

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-profile-4`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 7\. Insert Options

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-editor-3`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 8\. Resources Menu

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-support-3`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 9\. Theme Selector

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-settings-1`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

## 10\. Account Settings

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dropdown-profile-3`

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
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdown__open: ${open},
  dropdown__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdown__init();
  },

  dropdown__init() {
    this.dropdown__updateIsMobile();
    window.addEventListener('resize', () => this.dropdown__updateIsMobile());
  },
  
  dropdown__updateIsMobile() {
    this.dropdown__isMobile = window.innerWidth < 768;
  },
  
  dropdown__toggle() {
    this.dropdown__open = !this.dropdown__open;
    this.dropdown__dispatchOpenChange();
  },

  dropdown__close() {
    this.dropdown__open = false;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__openMenu() {
    this.dropdown__open = true;
    this.dropdown__dispatchOpenChange();
  },
  
  dropdown__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dropdown__open)` : ''}
  },

  dropdown__isOpen() {
    return this.dropdown__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="dropdown__close"
  @click.outside="dropdown__close"
  data-slot="dropdown-menu"
  class={cn('group/dropdown-menu relative inline-block', className)}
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
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 0,
  side = 'bottom',
  sideOffset = 4,
  ...alpineProps
} = Astro.props

// Calculate positioning classes based on align and side props
const getPositionClasses = () => {
  let classes = ''

  // Side positioning
  switch (side) {
    case 'top':
      classes += ' bottom-full mb-2 '
      break
    case 'bottom':
      classes += ' top-full mt-2 '
      break
    case 'left':
      classes += ' right-full mr-2 '
      break
    case 'right':
      classes += ' left-full ml-2 '
      break
  }

  // Align positioning
  if (side === 'top' || side === 'bottom') {
    switch (align) {
      case 'start':
        classes += ' left-0 '
        break
      case 'center':
        classes += ' left-1/2 -translate-x-1/2 '
        break
      case 'end':
        classes += ' right-0 '
        break
    }
  } else {
    switch (align) {
      case 'start':
        classes += ' top-0 '
        break
      case 'center':
        classes += ' top-1/2 -translate-y-1/2 '
        break
      case 'end':
        classes += ' bottom-0 '
        break
    }
  }

  return classes
}
---

<div
  x-show="dropdown__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-content"
  class={cn(
    'absolute z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    getPositionClasses(),
    className
  )}
  x-bind:style="{
    '--align-offset': '${alignOffset}px',
    '--side-offset': '${sideOffset}px'
  }"
  role="menu"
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
  data-slot="dropdown-menu-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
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
  inset?: boolean
  disabled?: boolean
  onSelect?: string
  href?: string
  target?: string
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  inset = false,
  disabled = false,
  onSelect,
  href,
  target,
  shortcut,
  ...alpineProps
} = Astro.props

const Tag = href ? 'a' : 'div'
---

<Tag
  x-data={`{ 
    dropdown__disabled: ${disabled}, 
    dropDown__OnSelectExist: ${onSelect ? true : false},
    dropDown__FnOnSelect: ${onSelect ? `'${onSelect}'` : 'null'},
    dropdown__Href: '${href || ''}',
    dropdown__Target: '${target || '_self'}'
  }`}
  x-on:click="dropdown__disabled && dropDown__OnSelectExist ? dropDown__FnOnSelect():''"
  x-bind:data-state="dropdown__disabled?'disabled' : 'enabled'"
  x-on:keydown.enter="!dropdown__disabled && dropdown__Href ? window.open(dropdown__Href, dropdown__Target) : ''"
  x-bind:data-inset={inset}
  data-slot="dropdown-menu-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-disabled:pointer-events-none data-disabled:opacity-50',
    inset && 'pl-8',
    href && 'cursor-pointer',
    className
  )}
  role="menuitem"
  href={href}
  target={target}
  tabindex={disabled ? '-1' : '0'}
  {...alpineProps}
>
  <slot />
  {shortcut && <span class="ml-auto text-xs tracking-widest opacity-60">{shortcut}</span>}
</Tag>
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
  data-slot="dropdown-menu-label"
  class={cn('px-2 py-1.5 text-sm font-semibold', className)}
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
  data-slot="dropdown-menu-separator"
  role="separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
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
interface Props {
  class?: string
  open?: boolean
  [key: string]: any
}

const { class: className, open = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dropdownSub__open: ${open},
  dropdownSub__isMobile: window.innerWidth < 768,
  
  init() {
    this.dropdownSub__init();
  },

  dropdownSub__init() {
    this.dropdownSub__updateIsMobile();
    window.addEventListener('resize', () => this.dropdownSub__updateIsMobile());
  },
  
  dropdownSub__updateIsMobile() {
    this.dropdownSub__isMobile = window.innerWidth < 768;
  },
  
  dropdownSub__toggle() {
    this.dropdownSub__open = !this.dropdownSub__open;
  },

  dropdownSub__close() {
    this.dropdownSub__open = false;
  },
  
  dropdownSub__openMenu() {
    this.dropdownSub__open = true;
  },

  dropdownSub__isOpen() {
    return this.dropdownSub__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="sub-root"
  @keydown.escape="dropdownSub__close"
  data-slot="dropdown-menu-sub"
  class={cn('group/dropdown-menu-sub relative', className)}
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
  x-show="dropdownSub__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
  data-slot="dropdown-menu-sub-content"
  class={cn(
    'absolute left-full top-0 z-50 min-w-32 overflow-hidden rounded-md border border-border bg-popover p-1 text-popover-foreground shadow-md',
    className
  )}
  role="menu"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  disabled?: boolean
  aschild?: boolean
  [key: string]: any
}

const { class: className, aschild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  aschild ? (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
        ...alpineProps,
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  ) : (
    <div
      x-on:click="!disabled && dropdownSub__toggle()"
      x-on:mouseenter="!dropdownSub__isMobile && dropdownSub__openMenu()"
      {...{
        'x-on:keydown.space.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.enter.prevent': '!disabled && dropdownSub__toggle()',
        'x-on:keydown.arrow-right.prevent': 'dropdownSub__openMenu()',
      }}
      x-bind:aria-expanded="dropdownSub__isOpen()"
      x-bind:data-state="dropdownSub__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-sub-trigger"
      class={cn(
        'flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground',
        disabled && 'pointer-events-none opacity-50',
        className
      )}
      role="menuitem"
      tabindex={disabled ? '-1' : '0'}
      {...alpineProps}
    >
      <slot />
      <ChevronRight class="ml-auto h-4 w-4" x-bind:class="{ 'rotate-90': dropdownSub__isOpen() }" />
    </div>
  )
}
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
  [key: string]: any
}

const { class: className, disabled = false, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="dropdown__toggle()"
      {...{
        'x-on:keydown.space.prevent': 'dropdown__toggle()',
        'x-on:keydown.enter.prevent': 'dropdown__toggle()',
        'x-on:keydown.arrow-down.prevent': 'dropdown__openMenu()',
      }}
      x-bind:aria-expanded="dropdown__isOpen()"
      x-bind:data-state="dropdown__isOpen() ? 'open' : 'closed'"
      data-slot="dropdown-menu-trigger"
      class={cn(
        'inline-flex h-10 items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=open]:bg-accent data-[state=open]:text-accent-foreground cursor-pointer',
        className
      )}
      aria-haspopup="menu"
      disabled={disabled}
      type="button"
      {...alpineProps}
    >
      <slot />
      <ChevronDown
        class="relative top-px ml-1 h-4 w-4 transition-transform duration-200"
        x-bind:class="{ 'rotate-180': dropdown__isOpen() }"
      />
    </button>
  )
}
```

Select a file to view its code

Loading more…

## Dropdown Menu: Build Dynamic, Interactive Collapsible Content

The Dropdown Menu is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Dropdown Menu?

The Dropdown Menu is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Dropdown Menu?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Dropdown Menu comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Dropdown Menu in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Dropdown Menu?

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

`npx uixblocks@latest add dropdown-menu`

Terminal

`pnpm dlx uixblocks@latest add dropdown-menu`

Terminal

`yarn dlx uixblocks@latest add dropdown-menu`