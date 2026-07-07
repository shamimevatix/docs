# Source: https://uixblocks-frontend.js.uxdx.cc/components/pagination

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Pagination

Browse Pagination components.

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

## 1\. Pagination — Spacious

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-spacious`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 2\. Pagination — Compact

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-compact`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 3\. Pagination — Large Size

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-large-size`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 4\. Pagination — Default Size

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-default-size`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 5\. Pagination — Small Size

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-small-size`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 6\. Pagination — Disabled State

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-disabled-state`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 7\. Pagination — Many Pages

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-many-pages`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 8\. Pagination — Both Ellipsis

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-both-ellipsis`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 9\. Pagination — End Ellipsis

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-end-ellipsis`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

## 10\. Pagination — Start Ellipsis

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/pagination-start-ellipsis`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<nav
  role="navigation"
  aria-label="pagination"
  class={cn('mx-auto flex w-full justify-center', className)}
  {...rest}
>
  <slot />
</nav>
```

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

const { class: className, ...rest } = Astro.props
---

<ul class={cn('flex flex-row items-center gap-1', className)} {...rest}>
  <slot />
</ul>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Ellipsis } from '@lucide/astro'

interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<span class={cn('flex h-10 w-10 items-center justify-center', className)} {...rest}>
  <Ellipsis class="h-4 w-4" />
  <span class="sr-only">More pages</span>
</span>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  class?: string
  [key: string]: any
}

const { class: className, ...rest } = Astro.props
---

<li class={cn('inline-flex items-center justify-center gap-2', className)} {...rest}>
  <slot />
</li>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
export interface Props {
  href?: string
  class?: string
  size?: 'default' | 'sm' | 'lg' | 'icon'
  isActive?: boolean
  disabled?: boolean
  [key: string]: any
}

const {
  href,
  class: className,
  size = 'icon',
  isActive = false,
  disabled = false,
  ...rest
} = Astro.props

const sizeClasses = {
  default: 'h-10 px-4 py-2',
  sm: 'h-9 px-3',
  lg: 'h-11 px-8',
  icon: 'h-10 w-10',
}

const baseClasses = cn(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium border border-input',
  'ring-offset-background transition-colors cursor-pointer',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  sizeClasses[size],
  isActive
    ? 'bg-gray-700 text-white pointer-events-none'
    : 'hover:bg-accent hover:text-accent-foreground',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled && !isActive ? (
    <a href={href} aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </a>
  ) : (
    <span aria-current={isActive ? 'page' : undefined} class={baseClasses} {...rest}>
      <slot />
    </span>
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
import { ChevronRight } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </a>
  ) : (
    <span aria-label="Go to next page" class={baseClasses} {...rest}>
      <slot>
        <span>Next</span>
        <ChevronRight class="h-4 w-4" />
      </slot>
    </span>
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
import { ChevronLeft } from '@lucide/astro'

export interface Props {
  href?: string
  class?: string
  disabled?: boolean
  [key: string]: any
}

const { href, class: className, disabled = false, ...rest } = Astro.props

const baseClasses = cn(
  'inline-flex h-10 items-center justify-center gap-1 rounded-md px-4 text-sm font-medium',
  'ring-offset-background transition-colors cursor-pointer',
  'hover:bg-accent hover:text-accent-foreground',
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
  disabled && 'pointer-events-none opacity-50',
  className
)
---

{
  href && !disabled ? (
    <a href={href} aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </a>
  ) : (
    <span aria-label="Go to previous page" class={baseClasses} {...rest}>
      <slot>
        <ChevronLeft class="h-4 w-4" />
        <span>Previous</span>
      </slot>
    </span>
  )
}
```

Select a file to view its code

Loading more…

## Pagination: Build Dynamic, Interactive Collapsible Content

The Pagination is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Pagination?

The Pagination is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Pagination?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Pagination comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Pagination in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Pagination?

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

`npx uixblocks@latest add pagination`

Terminal

`pnpm dlx uixblocks@latest add pagination`

Terminal

`yarn dlx uixblocks@latest add pagination`