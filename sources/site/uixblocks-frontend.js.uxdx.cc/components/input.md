# Source: https://uixblocks-frontend.js.uxdx.cc/components/input

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Input

Browse Input components.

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

## 1\. Live Validation

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-validation-5`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 2\. Multiple Validation

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-validation-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 3\. Warning State

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-validation-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 4\. Success State

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-validation-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 5\. Error State

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-validation-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 6\. Currency Input

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-special-5`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 7\. Disabled Input

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-special-4`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 8\. Range Slider

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-special-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 9\. Time Input

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-special-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

## 10\. File Input

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/input-special-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url' | 'search'
  value?: string | number
  placeholder?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  id?: string
  name?: string
  min?: number
  max?: number
  step?: number
  minlength?: number
  maxlength?: number
  pattern?: string
  autocomplete?: string
  error?: boolean
  [key: string]: any
}

const {
  class: className,
  type = 'text',
  value = '',
  placeholder = 'Start typing...',
  disabled = false,
  readonly = false,
  required = false,
  id,
  name,
  min,
  max,
  step,
  minlength,
  maxlength,
  pattern,
  autocomplete,
  error = false,
  ...alpineProps
} = Astro.props

const inputData = `{
  input__value: '${value}',
  input__type: '${type}',
  input__disabled: ${disabled},
  input__readonly: ${readonly},
  input__error: ${error},
  
  init() {
    this.$refs.input.value = this.input__value;
  },
  
  input__handleInput() {
    this.input__value = this.$refs.input.value;
    this.$dispatch('input-change', { 
      value: this.input__value,
      name: '${name}',
      type: this.input__type
    });
  },
  
  input__clear() {
    this.input__value = '';
    this.$refs.input.value = '';
    this.$refs.input.focus();
  },
  
  input__setValue(newValue) {
    this.input__value = newValue;
    this.$refs.input.value = newValue;
  }
}`
---

<div x-data={inputData} class={cn('relative', className)} {...alpineProps}>
  <input
    x-ref="input"
    x-bind:type="input__type"
    x-bind:value="input__value"
    placeholder={placeholder}
    x-bind:disabled="input__disabled"
    x-bind:readonly="input__readonly"
    required={required}
    id={id}
    name={name}
    min={min}
    max={max}
    step={step}
    minlength={minlength}
    maxlength={maxlength}
    pattern={pattern}
    autocomplete={autocomplete}
    x-on:input="input__handleInput()"
    class={cn(
      'flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-gray-400',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500',
      'disabled:cursor-not-allowed disabled:opacity-50',
      'read-only:cursor-default read-only:bg-gray-50',
      'data-[error=true]:border-red-500 data-[error=true]:focus-visible:ring-red-500',
      'transition-colors'
    )}
    x-bind:data-error="input__error.toString()"
  />
</div>
```

Select a file to view its code

Loading more…

## Input: Build Dynamic, Interactive Collapsible Content

The Input is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Input?

The Input is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Input?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Input comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Input in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Input?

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

`npx uixblocks@latest add input`

Terminal

`pnpm dlx uixblocks@latest add input`

Terminal

`yarn dlx uixblocks@latest add input`