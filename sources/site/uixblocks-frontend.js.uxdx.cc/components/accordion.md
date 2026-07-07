# Source: https://uixblocks-frontend.js.uxdx.cc/components/accordion

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Accordion

Explore the collection of awesome uixblocks Accordion Components, featuring 16 accordion variants designed for customizable, and interactive UI elements built with React and Tailwind CSS.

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

## 1\. Multiple Open

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-mode-1`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 2\. Form with Plus Trigger

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-form-2`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 3\. Form

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-form-1`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 4\. Tabs with Plus Trigger

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-tabs-2`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 5\. Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-tabs-1`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 6\. Multi-level with Plus Trigger

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-multi-3`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 7\. Multi-level with Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-multi-2`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 8\. Multi-level

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-multi-1`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 9\. Full Featured

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-featured-1`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

## 10\. Subtitle with Left Icon

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/accordion-subtitle-3`

```
---
// Accordion.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

export const overflowVariants = {
  auto: 'overflow-auto', // Scrollbars when needed
  fixed: 'overflow-hidden', // Clip content
  expand: '', // No constraints, content determines size
  wrap: 'flex-wrap', // Flex items wrap to new lines
  show: 'overflow-visible', // Show all content, can spill out
}
const accordionVariants = cva('relative w-full', {
  variants: {
    maxWidth: {
      sm: 'max-w-sm',
      md: 'max-w-md',
      lg: 'max-w-lg',
      xl: 'max-w-xl',
      full: 'max-w-full',
    },
    centered: {
      true: 'mx-auto',
      false: '',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionVariants> {
  maxWidth?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  centered?: boolean
  mode?: 'single' | 'multiple'
  class?: string
  [key: string]: any
}

const {
  maxWidth = 'md',
  centered = true,
  overflow = 'fixed',
  mode = 'single',
  class: className,
  ...alpineProps
} = Astro.props

const defaultXData = `{
    accordion__mode: '${mode}',
    accordion__active: '${mode}' === 'multiple' ? [] : '',
    accordion__toggle(id) {
      console.log("accordion__toggle:", id)
      if (this.accordion__mode === 'multiple') {
        if (this.accordion__active.includes(id)) {
          this.accordion__active = this.accordion__active.filter(i => i !== id);
        } else {
          this.accordion__active.push(id);
        }
      } else {
        this.accordion__active = this.accordion__active === id ? '' : id;
      }
    },
    accordion__isOpen(id) {
      return this.accordion__mode === 'multiple'
        ? this.accordion__active.includes(id)
        : this.accordion__active === id;
    }
  }`
---

<div
  x-data={defaultXData}
  {...alpineProps}
  class={cn(accordionVariants({ maxWidth, centered, overflow }), className)}
>
  <slot />
</div>
```

```
---
// AccordionItem.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'

const accordionItemVariants = cva(
  'duration-200 ease-out bg-background border border-border rounded-md cursor-pointer group mb-2',
  {
    variants: {
      variant: {
        default: 'bg-background border-border',
        elevated: 'bg-background border-border shadow-elevated',
        flat: 'bg-background border-border shadow-flat',
      },
    },
  }
)

export interface Props extends VariantProps<typeof accordionItemVariants> {
  variant?: 'default' | 'elevated' | 'flat'
  class?: string
  [key: string]: any
}

const { variant = 'default', class: className, ...alpineProps } = Astro.props
---

<div
  x-data="{ id: $id('accordion') }"
  class={cn(accordionItemVariants({ variant }), className)}
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// AccordionTrigger.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'
import { Plus, Minus, ChevronDown } from '@lucide/astro'

const accordionTriggerVariants = cva(
  'flex items-center justify-between w-full text-left cursor-pointer',
  {
    variants: {
      variant: {
        default: 'hover:opacity-80',
        subtle: 'opacity-70 hover:opacity-100',
      },
      overflow: overflowVariants,
    },
  }
)

export interface Props extends VariantProps<typeof accordionTriggerVariants> {
  iconType?: 'chevron' | 'plus'
  text?: string
  variant?: 'default' | 'subtle'
  class?: string
  asChild?: boolean
  [key: string]: any
}

const {
  iconType = 'chevron',
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  asChild = false,
  ...alpineProps
} = Astro.props
---

{
  asChild ? (
    <div
      x-on:click="accordion__toggle(id)"
      class={cn(accordionTriggerVariants({ variant, overflow }), className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-on:click="accordion__toggle(id)"
      class={cn(
        accordionTriggerVariants({ variant, overflow }),
        'text-base p-4 font-semibold text-foreground select-none',
        className
      )}
      type="button"
      {...alpineProps}
    >
      {text ? <span x-text={text} /> : <slot />}

      <div class="relative flex items-center justify-center w-6 h-6 duration-300 ease-out ml-4">
        <slot name="icon">
          {iconType === 'plus' ? (
            <div class="relative flex items-center justify-center">
              <Plus
                class="w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': accordion__isOpen(id) }"
              />
              <Minus
                class="absolute w-4 h-4 text-muted-foreground group-hover:text-foreground transition-all duration-300"
                x-bind:class="{ 'opacity-0': !accordion__isOpen(id) }"
              />
            </div>
          ) : (
            <ChevronDown
              class="w-5 h-5 text-muted-foreground group-hover:text-foreground transition-transform duration-200"
              x-bind:class="{ 'rotate-180': accordion__isOpen(id) }"
            />
          )}
        </slot>
      </div>
    </button>
  )
}
```

```
---
// AccordionContent.astro

import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { cva, type VariantProps } from 'class-variance-authority'
import { overflowVariants } from './Accordion.astro'

const accordionContentVariants = cva('px-4 pb-4 pt-2', {
  variants: {
    variant: {
      default: 'text-sm text-muted-foreground leading-relaxed',
      emphasized: 'font-medium text-base text-foreground',
    },
    overflow: overflowVariants,
  },
})

export interface Props extends VariantProps<typeof accordionContentVariants> {
  text?: string
  variant?: 'default' | 'emphasized'
  class?: string
  [key: string]: any
}

const {
  variant = 'default',
  overflow = 'fixed',
  text,
  class: className,
  ...alpineProps
} = Astro.props
---

<div x-show="accordion__isOpen(id)" x-cloak x-collapse {...alpineProps}>
  <div class={cn(accordionContentVariants({ variant, overflow }), className)}>
    {text ? <span x-text={text} /> : <slot />}
  </div>
</div>
```

Select a file to view its code

Loading more…

## Accordion: Build Dynamic, Interactive Collapsible Content

The Accordion is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Accordion?

The Accordion is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Accordion?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Accordion comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Accordion in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Accordion?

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

`npx uixblocks@latest add accordion`

Terminal

`pnpm dlx uixblocks@latest add accordion`

Terminal

`yarn dlx uixblocks@latest add accordion`