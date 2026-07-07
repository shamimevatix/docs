# Source: https://uixblocks-frontend.js.uxdx.cc/components/button

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Button

Browse Button components.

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

## 1\. Async success (outline)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-async-success-outline`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 2\. Async icon (outline)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-async-icon-outline`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 3\. Async progress (default)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-async-progress-default`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 4\. Async error (secondary)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-async-error-secondary`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 5\. Async success (default)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-async-success-default`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 6\. Expand button (outline)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-expand-outline`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 7\. Expand button (default)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-expand-default`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 8\. Morph button (secondary)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-morph-secondary`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 9\. Morph button (default)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-morph-default`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

## 10\. Typewriter secondary (auto)

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/button-typewriter-secondary-auto`

```
---
//Button.astro
import { cva, type VariantProps } from 'class-variance-authority'
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
  {
    defaultVariants: {
      size: 'default',
      variant: 'default',
      rounded: 'default',
    },
    variants: {
      size: {
        clear: '',
        default: 'h-10 px-4 py-2 ',
        icon: 'h-10 w-10',
        lg: 'h-11 px-8',
        sm: 'h-9 px-3',
      },
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60',
        outline:
          'border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      rounded: {
        default: 'rounded',
        full: 'rounded-full',
        lg: 'rounded-lg',
        none: 'rounded-none',
      },
    },
  }
)

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  class?: string
  href?: string
  // Alpine.js pass-through
  [key: string]: any
}

const {
  rounded = 'default',
  variant = 'default',
  size = 'default',
  effect,
  disabled = false,
  type = 'button',
  class: className,
  href,
  ':href': dynamicHref,
  ...alpineProps
} = Astro.props

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? 'a' : 'button'
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ':href': dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
```

Select a file to view its code

Loading more…

## Button: Build Dynamic, Interactive Collapsible Content

The Button is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Button?

The Button is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Button?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Button comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Button in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Button?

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

`npx uixblocks@latest add button`

Terminal

`pnpm dlx uixblocks@latest add button`

Terminal

`yarn dlx uixblocks@latest add button`