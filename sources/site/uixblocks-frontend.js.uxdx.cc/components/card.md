# Source: https://uixblocks-frontend.js.uxdx.cc/components/card

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Card

Browse Card components.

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

## 1\. Card/Notification Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-notify-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 2\. Card/Pricing Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-pricing-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 3\. Card/Repository Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-stats-2`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 4\. Card/Stats Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-stats-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 5\. Card/Profile Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-social-2`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 6\. Card/Meeting Notes Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-social-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 7\. Card/Product Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-image-2`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 8\. Card/Image Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-image-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 9\. Card/Signup Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-form-2`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

## 10\. Card/Login Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/card-form-1`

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

<div
  data-slot="card"
  class={cn(
    'bg-card text-card-foreground flex flex-col gap-6 rounded-xl border py-6 shadow-sm',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-content" class={cn('px-6', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-header"
  class={cn(
    '@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6',
    className
  )}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-title" class={cn('leading-none font-semibold', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div data-slot="card-description" class={cn('text-muted-foreground text-sm', className)} {...rest}>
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-footer"
  class={cn('flex items-center px-6 [.border-t]:pt-6', className)}
  {...rest}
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
const { class: className, ...rest } = Astro.props
---

<div
  data-slot="card-action"
  class={cn('col-start-2 row-span-2 row-start-1 self-start justify-self-end', className)}
  {...rest}
>
  <slot />
</div>
```

Select a file to view its code

Loading more…

## Card: Build Dynamic, Interactive Collapsible Content

The Card is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Card?

The Card is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Card?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Card comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Card in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Card?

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

`npx uixblocks@latest add card`

Terminal

`pnpm dlx uixblocks@latest add card`

Terminal

`yarn dlx uixblocks@latest add card`