# Source: https://uixblocks-frontend.js.uxdx.cc/components/collapsible

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Collapsible

Browse Collapsible components.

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

## 1\. FAQ Item Collapsible with Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-faq-icon`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 2\. FAQ Item Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-faq-item`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 3\. Card Collapsible with Icon Header

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-card-icon`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 4\. Card Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-card`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 5\. Warning Outline Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-warning-outline`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 6\. Dashed Outline Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-dashed-outline`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 7\. Outlined Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-outlined`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 8\. Inline Trigger Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-inline-trigger`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 9\. Text-only Collapsible

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-text-only`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 10\. Collapsible with Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/collapsible-with-icon`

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
  defaultOpen?: boolean
  disabled?: boolean
  onOpenChange?: string
  [key: string]: any
}

const {
  class: className,
  open,
  defaultOpen = false,
  disabled = false,
  onOpenChange,
  ...alpineProps
} = Astro.props

const initialOpen = typeof open === 'boolean' ? open : defaultOpen

const collapsibleData = `{
  collapsible__open: ${initialOpen},
  collapsible__disabled: ${disabled},

  collapsible__toggle() {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !this.collapsible__open;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__setOpen(value) {
    if (this.collapsible__disabled) return;
    this.collapsible__open = !!value;
    this.collapsible__dispatchOpenChange();
  },

  collapsible__isOpen() {
    return this.collapsible__open;
  },

  collapsible__dispatchOpenChange() {
    this.$dispatch('collapsible-change', { open: this.collapsible__open });
    ${onOpenChange ? `${onOpenChange}(this.collapsible__open)` : ''}
  }
}`
---

<div
  x-data={collapsibleData}
  data-slot="collapsible"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  data-disabled={disabled ? '' : undefined}
  class={cn(className)}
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
  forceMount?: boolean
  [key: string]: any
}

const { class: className, forceMount = false, ...alpineProps } = Astro.props
---

<div
  data-slot="collapsible-content"
  x-bind:data-state="collapsible__open ? 'open' : 'closed'"
  x-show={forceMount ? undefined : 'collapsible__open'}
  x-bind:hidden={forceMount ? undefined : '!collapsible__open'}
  x-collapse
  x-cloak
  class={cn('overflow-hidden', className)}
  {...alpineProps}
>
  <slot />
</div>

<style is:global>
  [x-cloak] {
    display: none !important;
  }
</style>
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
---

{
  asChild ? (
    <div
      data-slot="collapsible-trigger"
      role="button"
      tabindex="0"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-on:click="collapsible__toggle()"
      x-on:keydown.enter.prevent="collapsible__toggle()"
      x-on:keydown.space.prevent="collapsible__toggle()"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      data-slot="collapsible-trigger"
      x-bind:aria-expanded="collapsible__open ? 'true' : 'false'"
      x-bind:data-state="collapsible__open ? 'open' : 'closed'"
      x-bind:data-disabled="collapsible__disabled ? '' : null"
      x-bind:disabled="collapsible__disabled"
      disabled={disabled}
      x-on:click="collapsible__toggle()"
      class={cn(
        'inline-flex items-center justify-between gap-2 outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

Loading more…

## Collapsible: Build Dynamic, Interactive Collapsible Content

The Collapsible is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Collapsible?

The Collapsible is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Collapsible?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Collapsible comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Collapsible in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Collapsible?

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

`npx uixblocks@latest add collapsible`

Terminal

`pnpm dlx uixblocks@latest add collapsible`

Terminal

`yarn dlx uixblocks@latest add collapsible`