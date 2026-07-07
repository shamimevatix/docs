# Source: https://uixblocks-frontend.js.uxdx.cc/components/navigation-menu

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Navigation Menu

Browse Navigation Menu components.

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

## 1\. Mixed Content Types

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-complex-5`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 2\. Dashboard-style with Stats

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-complex-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 3\. Tabbed Mega Menu

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-complex-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 4\. Multi-level Nested Navigation

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-complex-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 5\. Full Mega Menu

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-complex-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 6\. Industry Solutions

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-marketing-5`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 7\. Resources with Lead Magnets

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-marketing-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 8\. Case Studies & Testimonials

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-marketing-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 9\. Pricing Tiers Preview

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-marketing-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

## 10\. Product Showcase with CTA

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/nav-marketing-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  viewport?: boolean
  viewportWidth?: string
  [key: string]: any
}

const { class: className, viewport = true, viewportWidth, ...alpineProps } = Astro.props

const defaultXData = `{
  nav__openMenu: null,
  nav__viewport: ${viewport},
  nav__isMobile: window.innerWidth < 768,
  nav__isReady: false,
  
  init() {
    this.nav__init();
    // Mark as ready after initialization
    this.$nextTick(() => {
      this.nav__isReady = true;
    });
  },

  nav__init() {
    this.nav__updateIsMobile();
    window.addEventListener('resize', () => this.nav__updateIsMobile());
  },
  
  nav__updateIsMobile() {
    this.nav__isMobile = window.innerWidth < 768;
    // Close menu when switching to mobile
    if (this.nav__isMobile && this.nav__openMenu) {
      this.nav__openMenu = null;
    }
  },
  
  nav__toggleMenu(menuId) {
    if (!this.nav__isReady) return;
    this.nav__openMenu = this.nav__openMenu === menuId ? null : menuId;
  },

  nav__closeMenu(menuId) {
    if (this.nav__openMenu === menuId) {
      this.nav__openMenu = null;
    }
  },
  
  nav__close() {
    this.nav__openMenu = null;
  },
  
  nav__isOpen(menuId) {
    return this.nav__isReady && this.nav__openMenu === menuId;
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  @keydown.escape.window="nav__close"
  @click.outside="nav__close"
  data-slot="navigation-menu"
  data-viewport={viewport}
  class={cn(
    'group/navigation-menu relative hidden md:flex max-w-max flex-1 items-center justify-center',
    className
  )}
  {...alpineProps}
>
  <slot />
  {
    viewport && (
      <div class="absolute top-full left-0 isolate z-50 flex justify-center w-full md:w-auto">
        <div
          x-ref="viewport"
          x-show="nav__openMenu !== null"
          x-transition:enter="transition ease-out duration-200"
          x-transition:enter-start="opacity-0 scale-95"
          x-transition:enter-end="opacity-100 scale-100"
          x-transition:leave="transition ease-in duration-150"
          x-transition:leave-start="opacity-100 scale-100"
          x-transition:leave-end="opacity-0 scale-95"
          data-slot="navigation-menu-viewport"
          class={cn(
            'origin-top-center bg-popover text-popover-foreground relative mt-1.5 overflow-hidden rounded-md border shadow',
            viewportWidth || 'w-full md:w-auto'
          )}
        />
      </div>
    )
  }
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
  width?: 'auto' | 'full' | 'fit'
  align?: 'center' | 'start' | 'end'
  transition?: 'scale' | 'slide' | 'fade'
  [key: string]: any
}

const {
  class: className,
  width = 'auto',
  align = 'center',
  transition = 'scale',
  ...alpineProps
} = Astro.props

const widthClasses = {
  auto: 'md:w-auto',
  full: 'md:w-full',
  fit: 'md:w-fit',
}

const alignClasses = {
  center: 'md:left-1/2 md:-translate-x-1/2',
  start: 'md:left-0 md:translate-x-0',
  end: 'md:right-0 md:left-auto md:translate-x-0',
}

const transitions = {
  scale: {
    enter: 'opacity-0 scale-95',
    enterEnd: 'opacity-100 scale-100',
    leave: 'opacity-100 scale-100',
    leaveEnd: 'opacity-0 scale-95',
  },
  slide: {
    enter: 'opacity-0 -translate-y-2',
    enterEnd: 'opacity-100 translate-y-0',
    leave: 'opacity-100 translate-y-0',
    leaveEnd: 'opacity-0 -translate-y-2',
  },
  fade: {
    enter: 'opacity-0',
    enterEnd: 'opacity-100',
    leave: 'opacity-100',
    leaveEnd: 'opacity-0',
  },
}

const currentTransition = transitions[transition]
---

<div
  x-show="nav__isOpen(id)"
  x-cloak
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start={currentTransition.enter}
  x-transition:enter-end={currentTransition.enterEnd}
  x-transition:leave="transition ease-in duration-150"
  x-transition:leave-start={currentTransition.leave}
  x-transition:leave-end={currentTransition.leaveEnd}
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-content"
  class={cn(
    'top-0 left-0 w-full p-2 pr-2.5 md:absolute md:top-full',
    widthClasses[width],
    alignClasses[align],
    'group-data-[viewport=false]/navigation-menu:bg-popover group-data-[viewport=false]/navigation-menu:text-popover-foreground group-data-[viewport=false]/navigation-menu:top-full group-data-[viewport=false]/navigation-menu:left-0 group-data-[viewport=false]/navigation-menu:mt-1.5 group-data-[viewport=false]/navigation-menu:overflow-hidden group-data-[viewport=false]/navigation-menu:rounded-md group-data-[viewport=false]/navigation-menu:border group-data-[viewport=false]/navigation-menu:shadow',
    className
  )}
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
  x-show="nav__isOpen(id)"
  x-transition
  x-bind:data-state="nav__isOpen(id) ? 'visible' : 'hidden'"
  data-slot="navigation-menu-indicator"
  class={cn(
    'data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden',
    className
  )}
  {...alpineProps}
>
  <div class="bg-border relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm shadow-md"></div>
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

<li
  x-data="{ id: $id('navigation-menu-item') }"
  x-on:mouseleave="!nav__isMobile && nav__closeMenu(id)"
  x-bind:data-active="nav__isOpen(id)"
  data-slot="navigation-menu-item"
  class={cn('relative', className)}
  role="none"
  {...alpineProps}
>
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
import { ArrowRight } from '@lucide/astro'

interface Props {
  class?: string
  href: string
  showArrow?: boolean
  newTab?: boolean
  [key: string]: any
}

const { class: className, href, showArrow = false, newTab = false, ...alpineProps } = Astro.props
const newTabProps = newTab ? { rel: 'noopener noreferrer', target: '_blank' } : {}
---

<a
  data-slot="navigation-menu-link"
  href={href}
  class={cn(
    'data-[active=true]:focus:bg-accent data-[active=true]:hover:bg-accent data-[active=true]:bg-accent/50 data-[active=true]:text-accent-foreground hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus-visible:ring-ring/50 flex flex-col gap-1 rounded-sm font-medium! py-4! p-2 text-sm transition-all outline-none focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  role="menuitem"
  {...newTabProps}
  {...alpineProps}
>
  <slot />
  {showArrow && <ArrowRight class="ml-1 size-4 transition duration-300" />}
</a>
```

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

<ul
  data-slot="navigation-menu-list"
  class={cn('group flex flex-1 list-none items-center justify-center gap-1', className)}
  role="menubar"
  {...alpineProps}
>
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
import { ChevronDown } from '@lucide/astro'

interface Props {
  class?: string
  showChevron?: boolean
  href?: string | false
  [key: string]: any
}

export const navigationMenuTriggerStyle =
  'inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground'

const { class: className, href = false, showChevron = true, ...alpineProps } = Astro.props
const Comp = !href ? 'button' : 'a'
---

<Comp
  {...href ? { href } : {}}
  x-on:click.prevent="nav__toggleMenu(id)"
  x-on:mouseenter="!nav__isMobile && nav__toggleMenu(id)"
  x-bind:aria-expanded="nav__isOpen(id)"
  x-bind:data-state="nav__isOpen(id) ? 'open' : 'closed'"
  data-slot="navigation-menu-trigger"
  class={cn(
    'group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground disabled:pointer-events-none disabled:opacity-50 data-[state=open]:hover:bg-accent data-[state=open]:text-accent-foreground data-[state=open]:focus:bg-accent data-[state=open]:bg-accent/50 focus-visible:ring-ring/50 outline-none transition-[color,box-shadow] focus-visible:ring-[3px] focus-visible:outline-1 cursor-pointer',
    className
  )}
  aria-haspopup="menu"
  type={!href ? 'button' : undefined}
  {...alpineProps}
>
  <slot />
  {
    showChevron && (
      <ChevronDown
        class="relative top-px ml-1 size-5 transition duration-300"
        x-bind:class="{ 'rotate-180': nav__isOpen(id) }"
      />
    )
  }
</Comp>
```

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

<div class={cn('absolute top-full left-0 isolate z-50 flex justify-center')}>
  <div
    data-slot="navigation-menu-viewport"
    class={cn(
      'origin-top-center bg-popover text-popover-foreground relative mt-1.5 h-(--navigation-menu-viewport-height) w-full overflow-hidden rounded-md border shadow md:w-(--navigation-menu-viewport-width)',
      className
    )}
    {...alpineProps}
  >
  </div>
</div>
```

Select a file to view its code

Loading more…

## Navigation Menu: Build Dynamic, Interactive Collapsible Content

The Navigation Menu is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Navigation Menu?

The Navigation Menu is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Navigation Menu?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Navigation Menu comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Navigation Menu in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Navigation Menu?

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

`npx uixblocks@latest add navigation-menu`

Terminal

`pnpm dlx uixblocks@latest add navigation-menu`

Terminal

`yarn dlx uixblocks@latest add navigation-menu`