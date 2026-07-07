# Source: https://uixblocks-frontend.js.uxdx.cc/components/switch

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Switch

Browse Switch components.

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

## 1\. Switch in Item

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-cards-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 2\. Settings List

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-cards-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 3\. Feature Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-cards-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 4\. Settings Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-cards-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 5\. Square Theme Toggle

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-square-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 6\. Square Switch with Label

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-square-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 7\. Square Switch with Text

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-square-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 8\. Square Switch

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-square-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 9\. Volume Toggle

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-icons-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 10\. Icon with Label

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/switch-icons-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  size?: 'sm' | 'md' | 'lg'
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  size = 'md',
  ...alpineProps
} = Astro.props

const switchData = `{
  switch__checked: ${checked},
  switch__disabled: ${disabled},
  
  init() {
    this.$refs.switch.checked = this.switch__checked;
  },
  
  switch__toggle() {
    if (this.switch__disabled) return;
    this.switch__checked = !this.switch__checked;
    this.$refs.switch.checked = this.switch__checked;
    this.$dispatch('switch-change', { 
      checked: this.switch__checked,
      value: '${name}'
    });
  },
  
  switch__setChecked(newChecked) {
    this.switch__checked = newChecked;
    this.$refs.switch.checked = newChecked;
  }
}`

const sizeClasses = {
  sm: 'h-5 w-9',
  md: 'h-6 w-11',
  lg: 'h-7 w-13',
}

const thumbSizeClasses = {
  sm: 'h-4 w-4',
  md: 'h-5 w-5',
  lg: 'h-6 w-6',
}

const translateClasses = {
  sm: 'translate-x-4',
  md: 'translate-x-5',
  lg: 'translate-x-6',
}
---

<div x-data={switchData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="switch"
    x-ref="switch"
    x-bind:aria-checked="switch__checked.toString()"
    x-bind:aria-disabled="switch__disabled.toString()"
    x-on:click="switch__toggle()"
    x-on:keydown.prevent={`
      if ($event.key === ' ' || $event.key === 'Enter') switch__toggle();
    `}
    class={cn(
      'relative inline-flex items-center rounded-full transition-colors duration-200 ease-in-out',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50 cursor-pointer',
      sizeClasses[size]
    )}
    x-bind:class="switch__checked ? 'bg-blue-600' : 'bg-gray-300'"
    x-bind:disabled="switch__disabled"
    tabindex="0"
  >
    <span
      class={cn(
        'pointer-events-none inline-block transform rounded-full bg-white shadow-lg transition-transform duration-200 ease-in-out',
        thumbSizeClasses[size]
      )}
      x-bind:class={`switch__checked ? '${translateClasses[size]}' : 'translate-x-0.5'`}></span>
  </button>

  <input
    type="checkbox"
    x-bind:checked="switch__checked"
    x-bind:disabled="switch__disabled"
    id={id}
    name={name}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

Loading more…

## Switch: Build Dynamic, Interactive Collapsible Content

The Switch is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Switch?

The Switch is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Switch?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Switch comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Switch in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Switch?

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

`npx uixblocks@latest add switch`

Terminal

`pnpm dlx uixblocks@latest add switch`

Terminal

`yarn dlx uixblocks@latest add switch`