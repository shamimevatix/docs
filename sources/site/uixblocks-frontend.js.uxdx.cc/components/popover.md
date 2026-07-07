# Source: https://uixblocks-frontend.js.uxdx.cc/components/popover

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Popover

Browse Popover components.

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

## 1\. Popover — Feedback

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-feedback`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 2\. Popover — Filter

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-filter`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 3\. Popover — Notifications

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-notifications`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 4\. Popover — With Steps

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-with-steps`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 5\. Popover — With Footer

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-with-footer`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 6\. Popover — Compact

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-compact`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 7\. Popover — With Divider

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-with-divider`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 8\. Popover — User Profile

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-user-profile`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 9\. Popover — With List

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-with-list`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

## 10\. Popover — Info Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/popover-info-icon`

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
  popover__open: ${open},
  popover__isMobile: window.innerWidth < 768,
  
  init() {
    this.popover__init();
  },

  popover__init() {
    this.popover__updateIsMobile();
    window.addEventListener('resize', () => this.popover__updateIsMobile());
  },
  
  popover__updateIsMobile() {
    this.popover__isMobile = window.innerWidth < 768;
  },
  
  popover__toggle() {
    this.popover__open = !this.popover__open;
    this.popover__dispatchOpenChange();
  },

  popover__close() {
    this.popover__open = false;
    this.popover__dispatchOpenChange();
  },
  
  popover__openPopover() {
    this.popover__open = true;
    this.popover__dispatchOpenChange();
  },
  
  popover__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.popover__open)` : ''}
  },

  popover__isOpen() {
    return this.popover__open;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape="popover__close"
  @click.outside="popover__close"
  data-slot="popover"
  class={cn('group/popover relative inline-block', className)}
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
  asChild?: boolean
  disabled?: boolean
  [key: string]: any
}

const { class: className, asChild = false, disabled = false, ...alpineProps } = Astro.props

const Tag = asChild ? 'fragment' : 'button'
---

{
  asChild ? (
    <div
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && popover__toggle()"
      x-bind:aria-expanded="popover__isOpen()"
      x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="popover-trigger"
      class={cn(
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      disabled="triggerDisabled"
      type="button"
      {...alpineProps}
    >
      <slot />
    </button>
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
interface Props {
  class?: string
  align?: 'start' | 'center' | 'end'
  alignOffset?: number
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  collisionBoundary?: string
  collisionPadding?: number
  sticky?: 'partial' | 'always'
  hideWhenDetached?: boolean
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  alignOffset = 10,
  side = 'bottom',
  sideOffset = 10,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

  // Side positioning with dynamic sideOffset
  switch (side) {
    case 'top':
      classes += ' bottom-full '
      break
    case 'bottom':
      classes += ' top-full '
      break
    case 'left':
      classes += ' right-full '
      break
    case 'right':
      classes += ' left-full '
      break
  }

  // Align positioning with dynamic alignOffset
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

// Generate inline styles for dynamic offsets
const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

  // Apply sideOffset based on side
  switch (side) {
    case 'top':
      styles.marginBottom = `${sideOffset}px`
      break
    case 'bottom':
      styles.marginTop = `${sideOffset}px`
      break
    case 'left':
      styles.marginRight = `${sideOffset}px`
      break
    case 'right':
      styles.marginLeft = `${sideOffset}px`
      break
  }

  // Apply alignOffset based on side and align
  if (alignOffset !== 0) {
    if (side === 'top' || side === 'bottom') {
      // For horizontal alignment offset
      if (align === 'center') {
        styles.transform = `translateX(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'left' : 'right'] = `${alignOffset}px`
      }
    } else {
      // For vertical alignment offset
      if (align === 'center') {
        styles.transform = `translateY(calc(-50% + ${alignOffset}px))`
      } else {
        styles[align === 'start' ? 'top' : 'bottom'] = `${alignOffset}px`
      }
    }
  }

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="popover__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="popover__isOpen() ? 'open' : 'closed'"
  data-slot="popover-content"
  class={cn(
    'absolute z-50 w-72 rounded-md border border-border bg-popover p-4 text-popover-foreground shadow-md outline-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="dialog"
  tabindex="-1"
  {...alpineProps}
>
  <slot />
</div>
```

Select a file to view its code

Loading more…

## Popover: Build Dynamic, Interactive Collapsible Content

The Popover is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Popover?

The Popover is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Popover?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Popover comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Popover in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Popover?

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

`npx uixblocks@latest add popover`

Terminal

`pnpm dlx uixblocks@latest add popover`

Terminal

`yarn dlx uixblocks@latest add popover`