# Source: https://uixblocks-frontend.js.uxdx.cc/components/dialog

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Dialog

Browse Dialog components.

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

## 1\. Modal Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-modal`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 2\. Large Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-large`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 3\. Dialog with Icon Header

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-icon-header`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 4\. Custom Trigger Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-custom-trigger`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 5\. Scrollable Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-scrollable`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 6\. Dialog with Input

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-input`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 7\. Success Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-success`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 8\. Warning Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-warning`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 9\. Dialog with Close Button

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-close-button`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

## 10\. Dialog with Form

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/dialog-form`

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
  modal?: boolean
  [key: string]: any
}

const { class: className, open = false, onOpenChange, modal = false, ...alpineProps } = Astro.props

const defaultXData = `{
  dialog__open: ${open},
  dialog__IsModal: ${modal},
  dialog__isMobile: window.innerWidth < 768,
  
  init() {
    this.dialog__init();
  },

  dialog__init() {
    this.dialog__updateIsMobile();
    window.addEventListener('resize', () => this.dialog__updateIsMobile());
    this.dialog__setupEventListeners();
  },
  
  dialog__updateIsMobile() {
    this.dialog__isMobile = window.innerWidth < 768;
  },
  
  dialog__setupEventListeners() {
    this.dialog__handleEscape();
    this.dialog__handleFocus();
  },
  
  dialog__toggle() {
    this.dialog__open = !this.dialog__open;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },

  dialog__close() {
    this.dialog__open = false;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__openDialog() {
    this.dialog__open = true;
    this.dialog__dispatchOpenChange();
    this.dialog__handleBodyScroll();
  },
  
  dialog__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.dialog__open)` : ''}
  },

  dialog__isOpen() {
    return this.dialog__open;
  },
  
  dialog__handleBodyScroll() {
    if (this.dialog__open) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
  },
  
  dialog__handleEscape() {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.dialog__open) {
        e.preventDefault();
        this.dialog__close();
      }
    });
  },
  
  dialog__handleFocus() {
    this.dialog__trapFocus();
  },
  
  dialog__trapFocus() {
    // Focus trap implementation for accessibility
    if (this.dialog__open) {
      const focusableElements = this.$refs.dialog?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements?.[0];
      if (firstElement) {
        firstElement.focus();
      }
    }
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  data-slot="dialog"
  data-modal={modal}
  class={cn('group/dialog relative', className)}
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
  open?: boolean
  onOpenChange?: string
  [key: string]: any
}

const { class: className, open = false, onOpenChange, ...alpineProps } = Astro.props
---

<!-- Overlay -->
<div
  x-cloak
  x-show="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('fixed inset-0 z-50 bg-black/50', className)}
  @click="!dialog__IsModal && dialog__close()"
  aria-hidden="true"
  data-slot="dialog-overlay"
  {...alpineProps}
>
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
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | '2xl' | 'full'
  [key: string]: any
}

const { class: className, maxWidth = 'md', ...alpineProps } = Astro.props

const maxWidthClasses = {
  sm: 'max-w-sm',
  md: 'max-w-md',
  lg: 'max-w-lg',
  xl: 'max-w-xl',
  '2xl': 'max-w-2xl',
  full: 'max-w-full',
}
---

<div
  x-show="dialog__isOpen()"
  x-cloak
  x-ref="dialog"
  x-trap="dialog__isOpen()"
  x-transition:enter="transition ease-out duration-300"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
  x-transition:leave="transition ease-in duration-200"
  x-transition:leave-start="opacity-100 scale-100"
  x-transition:leave-end="opacity-0 scale-95"
  x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
  data-slot="dialog-content"
  class={cn(
    'fixed left-1/2 top-1/2 z-60 grid w-full -translate-x-1/2 -translate-y-1/2 gap-4 border border-border bg-background p-6 shadow-lg duration-200',
    'sm:rounded-lg',
    maxWidthClasses[maxWidth],
    className
  )}
  role="dialog"
  aria-modal="true"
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
  data-slot="dialog-header"
  class={cn('flex flex-col space-y-1.5 text-center sm:text-left', className)}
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

<h2
  data-slot="dialog-title"
  class={cn('text-lg font-semibold leading-none tracking-tight', className)}
  id="dialog-title"
  {...alpineProps}
>
  <slot />
</h2>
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
  data-slot="dialog-description"
  class={cn('text-sm text-muted-foreground', className)}
  id="dialog-description"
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
  data-slot="dialog-footer"
  class={cn('flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2', className)}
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
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      data-slot="dialog-trigger"
      class="cursor-pointer"
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ triggerDisabled: ${disabled} }`}
      x-on:click="!triggerDisabled && dialog__toggle()"
      x-bind:aria-expanded="dialog__isOpen()"
      x-bind:data-state="dialog__isOpen() ? 'open' : 'closed'"
      x-bind:disabled="triggerDisabled"
      data-slot="dialog-trigger"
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

Select a file to view its code

Loading more…

## Dialog: Build Dynamic, Interactive Collapsible Content

The Dialog is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Dialog?

The Dialog is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Dialog?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Dialog comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Dialog in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Dialog?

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

`npx uixblocks@latest add dialog`

Terminal

`pnpm dlx uixblocks@latest add dialog`

Terminal

`yarn dlx uixblocks@latest add dialog`