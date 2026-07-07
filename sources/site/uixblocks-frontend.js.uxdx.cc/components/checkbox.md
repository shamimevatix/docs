# Source: https://uixblocks-frontend.js.uxdx.cc/components/checkbox

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Checkbox

Browse Checkbox components.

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

## 1\. Custom Indicator Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-custom-indicator`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 2\. Todo Style Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-todo-style`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 3\. Nested List Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-nested-list`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 4\. Horizontal List Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-horizontal-list`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 5\. Vertical List Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-vertical-list`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 6\. Right-Aligned Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-right-aligned`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 7\. Checkbox with Subtitle and Description

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-subtitle-description`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 8\. Checkbox with Subtitle

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-subtitle`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 9\. Checkbox with Description

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-description`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

## 10\. Indeterminate Checkbox

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/checkbox-indeterminate`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { Check, Minus } from '@lucide/astro'

interface Props {
  class?: string
  checked?: boolean
  disabled?: boolean
  id?: string
  name?: string
  value?: string
  required?: boolean
  indeterminate?: boolean
  [key: string]: any
}

const {
  class: className,
  checked = false,
  disabled = false,
  id,
  name,
  value,
  required = false,
  indeterminate = false,
  ...alpineProps
} = Astro.props

const checkboxData = `{
  checkbox__checked: ${checked},
  checkbox__indeterminate: ${indeterminate},
  checkbox__disabled: ${disabled},
  
  init() {
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$refs.checkbox.indeterminate = this.checkbox__indeterminate;
  },
  
  checkbox__toggle() {
    if (this.checkbox__disabled) return;
    this.checkbox__checked = !this.checkbox__checked;
    this.$refs.checkbox.checked = this.checkbox__checked;
    this.$dispatch('checkbox-change', { 
      checked: this.checkbox__checked,
      value: '${value}',
      name: '${name}'
    });
  },
  
  checkbox__setChecked(newChecked) {
    this.checkbox__checked = newChecked;
    this.$refs.checkbox.checked = newChecked;
  }
}`
---

<div x-data={checkboxData} class={cn('inline-flex items-center gap-2', className)} {...alpineProps}>
  <button
    type="button"
    role="checkbox"
    x-ref="checkbox"
    x-bind:aria-checked="checkbox__checked.toString()"
    x-bind:aria-disabled="checkbox__disabled.toString()"
    x-on:click="checkbox__toggle()"
    x-on:keydown.prevent={`if ($event.key === ' ' || $event.key === 'Enter') checkbox__toggle();`}
    class={cn(
      'relative h-5 w-5 rounded border border-gray-300 transition-all cursor-pointer',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'data-[state=checked]:bg-blue-600 data-[state=checked]:border-blue-600',
      'hover:border-gray-400'
    )}
    x-bind:data-state="checkbox__checked ? 'checked' : 'unchecked'"
    x-bind:disabled="checkbox__disabled"
    tabindex="0"
  >
    <Check
      x-show="checkbox__checked && !checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />

    <Minus
      x-show="checkbox__indeterminate"
      class="h-3 w-3 text-white absolute inset-0 m-auto"
      stroke-width={3}
    />
  </button>

  <input
    type="checkbox"
    x-bind:checked="checkbox__checked"
    x-bind:indeterminate="checkbox__indeterminate"
    x-bind:disabled="checkbox__disabled"
    id={id}
    name={name}
    x-bind:value={value}
    required={required}
    class="sr-only"
  />

  <slot />
</div>
```

Select a file to view its code

Loading more…

## Checkbox: Build Dynamic, Interactive Collapsible Content

The Checkbox is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Checkbox?

The Checkbox is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Checkbox?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Checkbox comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Checkbox in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Checkbox?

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

`npx uixblocks@latest add checkbox`

Terminal

`pnpm dlx uixblocks@latest add checkbox`

Terminal

`yarn dlx uixblocks@latest add checkbox`