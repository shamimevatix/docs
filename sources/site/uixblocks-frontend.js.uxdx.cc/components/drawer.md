# Source: https://uixblocks-frontend.js.uxdx.cc/components/drawer

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Drawer

Browse Drawer components.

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

## 1\. Quick Actions

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-top-quick-actions`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 2\. Command Bar

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-top-command`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 3\. Notification Banner

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-top-banner`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 4\. Search Bar

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-top-search`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 5\. Notifications

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-right-notifications`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 6\. Shopping Cart

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-right-cart`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 7\. Filter Panel

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-right-filter`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 8\. Settings Panel

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-right-settings`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 9\. File Explorer

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-left-file-explorer`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## 10\. With Search

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/drawer-left-search`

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
  side?: 'top' | 'right' | 'bottom' | 'left'
  /**
   * modal={true}  (default) — overlay shown, body scroll locked, focus
   *                           trapped, clicking outside closes the drawer.
   * modal={false}           — no overlay, page stays interactive, scroll
   *                           not locked, clicking outside does nothing.
   */
  modal?: boolean
  closeOnOutsideClick?: boolean
  closeOnEscape?: boolean
  [key: string]: any
}

const {
  class: className,
  open = false,
  side = 'bottom',
  modal = true,
  // derived from modal by default — still individually overridable
  closeOnOutsideClick = modal,
  closeOnEscape = true,
  ...alpineProps
} = Astro.props

const drawerData = `{
  drawer__open: ${open},
  drawer__side: '${side}',
  drawer__modal: ${modal},
  drawer__closeOnOutsideClick: ${closeOnOutsideClick},
  drawer__closeOnEscape: ${closeOnEscape},

  init() {
    const uid = Math.random().toString(36).slice(2, 9);
    this.drawer__titleId       = 'drawer-title-'       + uid;
    this.drawer__descriptionId = 'drawer-description-' + uid;

    // Body scroll lock — only in modal mode
    this.$watch('drawer__open', val => {
      if (this.drawer__modal) {
        document.body.style.overflow = val ? 'hidden' : '';
      }
    });

    // ESC key
    if (this.drawer__closeOnEscape) {
      this._escHandler = e => {
        if (e.key === 'Escape' && this.drawer__open) {
          this.drawer__close();
        }
      };
      document.addEventListener('keydown', this._escHandler);
      this.$el.addEventListener('remove', () =>
        document.removeEventListener('keydown', this._escHandler)
      );
    }
  },

  drawer__openDrawer() { this.drawer__open = true;  },
  drawer__close()      { this.drawer__open = false; },
  drawer__toggle()     { this.drawer__open = !this.drawer__open; },

  drawer__handleOverlayClick() {
    if (this.drawer__closeOnOutsideClick) this.drawer__close();
  },

  drawer__titleId: '',
  drawer__descriptionId: '',
}`
---

<div x-data={drawerData} data-slot="drawer" class={cn('', className)} {...alpineProps}>
  <slot />
</div>
```

```
---
// DrawerClose.astro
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
      role="button"
      tabindex="0"
      x-on:click="drawer__close()"
      x-on:keydown.enter="drawer__close()"
      x-on:keydown.space.prevent="drawer__close()"
      data-slot="drawer-close"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__close()"
      data-slot="drawer-close"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md border border-gray-300 bg-white px-4 py-2 text-sm font-medium text-gray-700',
        'hover:bg-gray-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
        className
      )}
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

```
---
// DrawerContent.astro
// side and modal are intentionally NOT props here.
// They are read directly from the parent <Drawer>'s Alpine state
// (drawer__side, drawer__modal) at runtime via x-bind:class and x-show.
// You only ever pass side/modal once — to <Drawer>.
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { X } from '@lucide/astro'

interface Props {
  class?: string
  showClose?: boolean
  /** Set false to hide the drag handle on top/bottom drawers. */
  withHandle?: boolean
  /**
   * When true, wraps <slot /> in a flex-1 overflow-y-auto container so
   * DrawerHeader and DrawerFooter stay pinned while only the body scrolls.
   */
  scrollable?: boolean
  [key: string]: any
}

const {
  class: className,
  showClose = true,
  withHandle = true,
  scrollable = false,
  ...alpineProps
} = Astro.props
---

<template x-teleport="body">
  <div x-show="drawer__open" class="fixed inset-0 z-50" data-slot="drawer-portal">
    <!-- ── Overlay — visible only in modal mode ── -->
    <div
      x-show="drawer__open && drawer__modal"
      x-cloak
      @click="drawer__handleOverlayClick()"
      x-transition:enter="transition-opacity duration-300 ease-out"
      x-transition:enter-start="opacity-0"
      x-transition:enter-end="opacity-100"
      x-transition:leave="transition-opacity duration-300 ease-in"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      class="fixed inset-0 bg-black/50"
      aria-hidden="true"
      data-slot="drawer-overlay"
    >
    </div>

    <!-- ── Panel ── -->
    <!--
      WHY x-bind:class for positioning/transitions instead of Astro-computed
      static classes:

      Previously, `side` was passed as an Astro prop so DrawerContent could
      compute position classes and x-transition:enter-start values at render
      time. That forced the user to pass `side` (and `modal`) twice.

      Now everything is driven by `drawer__side` / `drawer__modal` from the
      parent Drawer's Alpine scope, which is available here because Alpine
      binds teleported content back to its original scope.

      The transition technique changes slightly:
        - x-transition:enter/leave  → declare ONLY that a CSS transition exists
        - x-bind:class              → applies the correct translate at all times:
            open=true  → translate-x-0 translate-y-0  (on-screen)
            open=false → side-specific off-screen translate
      x-show sets display:none AFTER the leave transition finishes, so the
      slide-out animation always plays in full before the element is hidden.
    -->
    <div
      x-show="drawer__open"
      x-cloak
      x-ref="panel"
      x-bind:class="{
        // ── Position ──
        'top-0 inset-x-0':  drawer__side === 'top',
        'bottom-0 inset-x-0': drawer__side === 'bottom',
        'left-0 inset-y-0': drawer__side === 'left',
        'right-0 inset-y-0': drawer__side === 'right',

        // ── Size + rounding ──
        'w-full rounded-b-2xl': drawer__side === 'top',
        'w-full rounded-t-2xl': drawer__side === 'bottom',
        'h-full max-w-sm w-[85vw] rounded-r-2xl': drawer__side === 'left',
        'h-full max-w-sm w-[85vw] rounded-l-2xl': drawer__side === 'right',

        // ── Slide position: on-screen when open, off-screen when closed ──
        'translate-x-0 translate-y-0': drawer__open,
        '-translate-y-full': !drawer__open && drawer__side === 'top',
        'translate-y-full':  !drawer__open && drawer__side === 'bottom',
        '-translate-x-full': !drawer__open && drawer__side === 'left',
        'translate-x-full':  !drawer__open && drawer__side === 'right',
      }"
      x-transition:enter="transition-transform duration-300 ease-out"
      x-transition:leave="transition-transform duration-300 ease-in"
      x-trap.inert="drawer__open"
      role="dialog"
      aria-modal="true"
      x-bind:aria-labelledby="drawer__titleId"
      x-bind:aria-describedby="drawer__descriptionId"
      data-slot="drawer-content"
      class={cn('fixed z-50 flex flex-col bg-white shadow-2xl', className)}
      {...alpineProps}
    >
      <!-- ── Drag handle — top/bottom only ── -->
      {
        withHandle && (
          <div
            x-show="drawer__side === 'top' || drawer__side === 'bottom'"
            x-bind:class="{
            'mt-3 mb-1':            drawer__side === 'bottom',
            'mb-3 mt-1 order-last': drawer__side === 'top',
          }"
            class="group relative z-10 flex w-full shrink-0 cursor-grab items-center justify-center py-2 touch-none select-none active:cursor-grabbing"
            role="button"
            tabindex="0"
            aria-label="Drag to close"
            {...{
              'x-on:keydown.enter': 'drawer__close()',
              'x-on:keydown.space.prevent': 'drawer__close()',
            }}
            x-on:pointerdown="
            (function(e) {
              const panel    = $refs.panel
              const side     = drawer__side
              const isY      = side === 'top' || side === 'bottom'
              const startPos = isY ? e.clientY : e.clientX
              let delta      = 0
              let lastPos    = startPos
              let lastTime   = Date.now()
              let velocity   = 0

              e.currentTarget.setPointerCapture(e.pointerId)
              panel.style.transition = 'none'

              function onMove(ev) {
                const cur = isY ? ev.clientY : ev.clientX
                const now = Date.now()
                const dt  = now - lastTime || 1
                velocity  = (cur - lastPos) / dt * 1000
                lastPos   = cur
                lastTime  = now
                delta     = cur - startPos

                const towardExit =
                  (side === 'bottom' && delta > 0) ||
                  (side === 'top'    && delta < 0) ||
                  (side === 'right'  && delta > 0) ||
                  (side === 'left'   && delta < 0)

                const applied = towardExit ? delta : delta * 0.15

                panel.style.transform = isY
                  ? `translateY(${applied}px)`
                  : `translateX(${applied}px)`
              }

              function onUp() {
                panel.style.transition = ''
                const size = isY ? panel.offsetHeight : panel.offsetWidth

                const shouldClose =
                  (side === 'bottom' && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'top'    && (delta < -size * 0.35 || velocity <  -300)) ||
                  (side === 'right'  && (delta >  size * 0.35 || velocity >   300)) ||
                  (side === 'left'   && (delta < -size * 0.35 || velocity <  -300))

                if (shouldClose) {
                  drawer__close()
                } else {
                  panel.style.transform = ''
                }

                document.removeEventListener('pointermove', onMove)
                document.removeEventListener('pointerup',   onUp)
              }

              document.addEventListener('pointermove', onMove)
              document.addEventListener('pointerup',   onUp)
            })($event)
          "
          >
            <span
              class="h-1.5 w-12 rounded-full bg-gray-300 transition-colors group-hover:bg-gray-400 group-active:bg-gray-500"
              aria-hidden="true"
            />
          </div>
        )
      }

      <!-- ── Close button ── -->
      {
        showClose && (
          <button
            type="button"
            x-on:click="drawer__close()"
            class="absolute top-4 right-4 rounded-full p-1.5 text-gray-400 hover:text-gray-700 hover:bg-gray-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 transition-colors cursor-pointer"
            aria-label="Close drawer"
            data-slot="drawer-close-icon"
          >
            <X class="size-5" />
            <span class="sr-only">Close</span>
          </button>
        )
      }

      {
        scrollable ? (
          <div class="flex-1 overflow-y-auto" data-slot="drawer-scroll-area">
            <slot />
          </div>
        ) : (
          <slot />
        )
      }
    </div>
  </div>
</template>
```

```
---
// DrawerDescription.astro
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
  x-bind:id="drawer__descriptionId"
  class={cn('text-sm text-gray-500', className)}
  data-slot="drawer-description"
  {...alpineProps}
>
  <slot />
</p>
```

```
---
// DrawerFooter.astro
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
  class={cn(
    'flex flex-col-reverse sm:flex-row sm:justify-end gap-2 px-6 py-4 mt-auto border-t border-gray-100',
    className
  )}
  data-slot="drawer-footer"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerHeader.astro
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
  class={cn('flex flex-col gap-1.5 px-6 py-5', className)}
  data-slot="drawer-header"
  {...alpineProps}
>
  <slot />
</div>
```

```
---
// DrawerTitle.astro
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
  x-bind:id="drawer__titleId"
  class={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
  data-slot="drawer-title"
  {...alpineProps}
>
  <slot />
</h2>
```

```
---
// DrawerTrigger.astro
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  /**
   * When true the trigger renders a plain <div> so you can pass any
   * element as the trigger child (e.g. a custom <Button> component).
   */
  asChild?: boolean
  [key: string]: any
}

const { class: className, asChild = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      role="button"
      tabindex="0"
      x-on:click="drawer__openDrawer()"
      {...{
        'x-on:keydown.space.prevent': 'drawer__openDrawer()',
        'x-on:keydown.enter': 'drawer__openDrawer()',
      }}
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn('cursor-pointer', className)}
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      type="button"
      x-on:click="drawer__openDrawer()"
      x-bind:aria-expanded="drawer__open"
      data-slot="drawer-trigger"
      class={cn(
        'inline-flex items-center justify-center gap-2 rounded-md bg-gray-900 px-4 py-2 text-sm font-medium text-white',
        'hover:bg-gray-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        'disabled:pointer-events-none disabled:opacity-50 transition-colors cursor-pointer',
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

## Drawer: Build Dynamic, Interactive Collapsible Content

The Drawer is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Drawer?

The Drawer is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Drawer?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Drawer comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Drawer in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Drawer?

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

`npx uixblocks@latest add drawer`

Terminal

`pnpm dlx uixblocks@latest add drawer`

Terminal

`yarn dlx uixblocks@latest add drawer`