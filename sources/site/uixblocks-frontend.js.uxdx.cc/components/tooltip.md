# Source: https://uixblocks-frontend.js.uxdx.cc/components/tooltip

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Tooltip

Browse Tooltip components.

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

## 1\. Tooltip with Action

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-bonus-4`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 2\. Action Toolbar

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-bonus-3`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 3\. Status Tooltips

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-bonus-2`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 4\. Tooltip Alignment

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-bonus-1`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 5\. Tooltip with Image

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-content-4`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 6\. Keyboard Shortcut

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-content-3`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 7\. Tooltip with Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-content-2`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 8\. Title and Description

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-content-1`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 9\. Tooltip on Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-standard-4`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 10\. Tooltip with Longer Text

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tooltip-standard-3`

```
---
// Tooltip.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  delayDuration?: number
  [key: string]: any
}

const { class: className, delayDuration = 200, ...alpineProps } = Astro.props

const defaultXData = `{
  tooltip__open: false,
  tooltip__timeout: null,
  tooltip__delayDuration: ${delayDuration},
  
  tooltip__showWithDelay() {
    this.tooltip__timeout = setTimeout(() => {
      this.tooltip__open = true;
    }, this.tooltip__delayDuration);
  },
  
  tooltip__hide() {
    clearTimeout(this.tooltip__timeout);
    this.tooltip__open = false;
  },
  
  tooltip__isOpen() {
    return this.tooltip__open;
  }
}`
---

<div
  x-data={defaultXData}
  data-slot="tooltip"
  class={cn('group/tooltip relative inline-block', className)}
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
  side?: 'top' | 'bottom' | 'left' | 'right'
  sideOffset?: number
  [key: string]: any
}

const {
  class: className,
  align = 'center',
  side = 'top',
  sideOffset = 8,
  ...alpineProps
} = Astro.props

const getPositionClasses = () => {
  let classes = ''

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

const getOffsetStyles = () => {
  const styles: Record<string, string> = {}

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

  return styles
}

const offsetStyles = getOffsetStyles()
---

<div
  x-show="tooltip__isOpen()"
  x-cloak
  x-transition:enter="transition ease-out duration-100"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-75"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  data-slot="tooltip-content"
  class={cn(
    'absolute z-50 px-3 py-1.5 text-xs rounded-md bg-gray-900 text-white shadow-md pointer-events-none',
    getPositionClasses(),
    className
  )}
  style={offsetStyles}
  role="tooltip"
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
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:mouseenter="tooltip__showWithDelay()"
      x-on:mouseleave="tooltip__hide()"
      data-slot="tooltip-trigger"
      class={cn('inline-flex items-center justify-center', className)}
      type="button"
      aria-label="Show"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

Loading more…

## Tooltip: Build Dynamic, Interactive Collapsible Content

The Tooltip is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Tooltip?

The Tooltip is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Tooltip?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Tooltip comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Tooltip in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Tooltip?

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

`npx uixblocks@latest add tooltip`

Terminal

`pnpm dlx uixblocks@latest add tooltip`

Terminal

`yarn dlx uixblocks@latest add tooltip`