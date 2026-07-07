# Source: https://uixblocks-frontend.js.uxdx.cc/components/sheet

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Sheet

Browse Sheet components.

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

## 1\. Order Details

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-details-order`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 2\. Product Details

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-details-product`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 3\. Account Settings

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-settings-account`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 4\. Theme Settings

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-settings-theme`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 5\. Notification Preferences

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-settings-notifications`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 6\. App Preferences

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-settings-app`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 7\. Create New Item

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-form-create`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 8\. Search & Filter

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-form-filter`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 9\. Profile Edit

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-form-profile`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

## 10\. Contact Form

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/sheet-form-contact`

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
  sheet__isOpen: ${open},
  sheet__side: 'right',
  sheet__navStack: [],
  
  // Lifecycle
  init() {
    this.sheet__init();
  },
  
  sheet__init() {
    // Handle escape key and body overflow
    this.$watch('sheet__isOpen', (value) => {
      if (value) {
        document.body.style.overflow = 'hidden';
      } else {
        document.body.style.overflow = '';
        // Reset navigation stack when closing
        this.sheet__navStack = [];
      }
    });
  },
  
  // Methods
  sheet__open() {
    this.sheet__isOpen = true;
  },
  
  sheet__close() {
    this.sheet__isOpen = false;
  },
  
  sheet__toggle() {
    this.sheet__isOpen = !this.sheet__isOpen;
  },
  
  sheet__navigate(item) {
    if (item.children && item.children.length > 0) {
      this.sheet__navStack.push(item);
    } else if (item.href) {
      this.sheet__close();
    }
  },
  
  sheet__goBack() {
    this.sheet__navStack.pop();
  },
  
  sheet__getCurrentPanel() {
    return this.sheet__navStack.length > 0 
      ? this.sheet__navStack[this.sheet__navStack.length - 1] 
      : null;
  },
  
  sheet__handleKeydown(event) {
    if (event.key === 'Escape' && this.sheet__isOpen) {
      event.preventDefault();
      if (this.sheet__navStack.length > 0) {
        this.sheet__goBack();
      } else {
        this.sheet__close();
      }
    }
  },
  
  sheet__handleOverlayClick(event) {
    if (event.target === event.currentTarget) {
      this.sheet__close();
    }
  }
}`
---

<div
  x-data={defaultXData}
  class={className}
  {...alpineProps}
  @keydown.escape.window="sheet__handleKeydown($event)"
  data-slot="sheet"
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

<button
  type="button"
  @click="sheet__close()"
  class={cn('cursor-pointer', className)}
  data-slot="sheet-close"
  {...alpineProps}
>
  <slot />
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  side?: 'top' | 'right' | 'bottom' | 'left'
  showClose?: boolean
  [key: string]: any
}

const { class: className, side = 'right', showClose = true, ...alpineProps } = Astro.props
---

<!-- Portal container (overlay + content) -->
<template x-teleport="body">
  <div x-show="sheet__isOpen" class="fixed inset-0 z-50" data-slot="sheet-portal">
    <!-- Overlay -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      @click="sheet__handleOverlayClick($event)"
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      data-slot="sheet-overlay"
      aria-hidden="true"
    >
    </div>

    <!-- Content -->
    <div
      x-show="sheet__isOpen"
      x-cloak
      x-transition:enter="transition duration-500 ease-out"
      x-transition:enter-start={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-transition:enter-end="translate-0"
      x-transition:leave="transition duration-500 ease-in"
      x-transition:leave-start="translate-0"
      x-transition:leave-end={cn(
        side === 'right' && 'translate-x-full',
        side === 'left' && '-translate-x-full',
        side === 'top' && '-translate-y-full',
        side === 'bottom' && 'translate-y-full'
      )}
      x-trap.noscroll="sheet__isOpen"
      role="dialog"
      aria-modal="true"
      aria-labelledby="sheet-title"
      aria-describedby="sheet-description"
      class={cn(
        'bg-white fixed z-50 flex flex-col gap-4 shadow-lg',

        // Position
        side === 'right' && 'inset-y-0 right-0 h-full w-3/4 border-l sm:max-w-sm',
        side === 'left' && 'inset-y-0 left-0 h-full w-3/4 border-r sm:max-w-sm',
        side === 'top' && 'inset-x-0 top-0 h-auto border-b',
        side === 'bottom' && 'inset-x-0 bottom-0 h-auto border-t',

        className
      )}
      data-slot="sheet-content"
      {...alpineProps}
    >
      <slot />

      {
        showClose && (
          <button
            type="button"
            {...{ '@click': 'sheet__close()' }}
            class="absolute top-8 right-7 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-gray-950 focus:ring-offset-2 disabled:pointer-events-none cursor-pointer"
            aria-label="Close"
          >
            <X class="size-6" />
            <span class="sr-only">Close</span>
          </button>
        )
      }
    </div>
  </div>
</template>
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

<p
  id="sheet-description"
  class={cn('text-gray-500 text-sm', className)}
  data-slot="sheet-description"
  {...alpineProps}
>
  <slot />
</p>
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
  class={cn('mt-auto flex flex-col gap-2 p-4', className)}
  data-slot="sheet-footer"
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

<div class={cn('flex flex-col gap-1.5 p-4', className)} data-slot="sheet-header" {...alpineProps}>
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
  id="sheet-title"
  class={cn('text-gray-900 font-semibold', className)}
  data-slot="sheet-title"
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
import { Menu } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<button
  type="button"
  @click="sheet__toggle()"
  class={cn(
    'inline-flex items-center justify-center rounded-md p-2 text-gray-700 hover:bg-gray-100 hover:text-gray-900 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary touch-manipulation cursor-pointer',

    className
  )}
  data-slot="sheet-trigger"
  {...alpineProps}
>
  <Menu class="h-6 w-6" />
  <span class="sr-only">Toggle menu</span>
</button>
```

Select a file to view its code

Loading more…

## Sheet: Build Dynamic, Interactive Collapsible Content

The Sheet is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Sheet?

The Sheet is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Sheet?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Sheet comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Sheet in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Sheet?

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

`npx uixblocks@latest add sheet`

Terminal

`pnpm dlx uixblocks@latest add sheet`

Terminal

`yarn dlx uixblocks@latest add sheet`