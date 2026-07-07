# Source: https://uixblocks-frontend.js.uxdx.cc/components/tabs

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Tabs

Browse Tabs components.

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

## 1\. Tabs with Tables

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-content-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 2\. Tabs with Cards

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-content-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 3\. Tabs with Forms

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-content-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 4\. Scrollable Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-layout-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 5\. Full Width Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-layout-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 6\. Vertical Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-layout-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 7\. Nested Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-advanced-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 8\. Controlled Tabs

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-advanced-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 9\. Tabs with Badge Counts

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-advanced-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

## 10\. Tabs with Icons

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/tabs-standard-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  defaultValue?: string
  orientation?: 'horizontal' | 'vertical'
  activationMode?: 'automatic' | 'manual'
  [key: string]: any
}

const {
  class: className,
  defaultValue = '',
  orientation = 'horizontal',
  activationMode = 'automatic',
  ...alpineProps
} = Astro.props

const tabsData = `{
  tabs__value: '${defaultValue}',
  tabs__orientation: '${orientation}',
  tabs__activationMode: '${activationMode}',
  tabs__tabs: [],
  tabs__activeIndex: 0,
  
  init() {
    this.tabs__init();
  },
  
  tabs__init() {
    this.$nextTick(() => {
      this.tabs__updateTabs();
      this.tabs__setInitialTab();
    });
  },
  
  tabs__updateTabs() {
    const triggers = this.$el.querySelectorAll('[data-slot="tabs-trigger"]') || [];
    this.tabs__tabs = Array.from(triggers).map((trigger, index) => ({
      value: trigger.getAttribute('data-value'),
      disabled: trigger.hasAttribute('disabled'),
      index
    }));
    
    // Set initial value if not specified and tabs exist
    if (!this.tabs__value && this.tabs__tabs.length > 0) {
      this.tabs__value = this.tabs__tabs[0].value;
    }
  },
  
  tabs__setInitialTab() {
    if (this.tabs__value) {
      const tab = this.tabs__tabs.find(t => t.value === this.tabs__value);
      if (tab) {
        this.tabs__activeIndex = tab.index;
      }
    }
  },
  
  tabs__setValue(newValue) {
    const tab = this.tabs__tabs.find(t => t.value === newValue);
    if (tab && !tab.disabled) {
      this.tabs__value = newValue;
      this.tabs__activeIndex = tab.index;
      this.$dispatch('tab-change', { value: newValue, index: tab.index });
    }
  },
  
  tabs__getTabIndex(value) {
    const tab = this.tabs__tabs.find(t => t.value === value);
    return tab ? tab.index : -1;
  },
  
  tabs__isActive(value) {
    return this.tabs__value === value;
  },
  
  tabs__getNextTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const nextIndex = (currentTab.index + i) % this.tabs__tabs.length;
      const nextTab = this.tabs__tabs[nextIndex];
      if (!nextTab.disabled) {
        return nextTab;
      }
    }
    return null;
  },
  
  tabs__getPrevTab() {
    const currentTab = this.tabs__tabs.find(t => t.value === this.tabs__value);
    if (!currentTab) return null;
    
    for (let i = 1; i < this.tabs__tabs.length; i++) {
      const prevIndex = (currentTab.index - i + this.tabs__tabs.length) % this.tabs__tabs.length;
      const prevTab = this.tabs__tabs[prevIndex];
      if (!prevTab.disabled) {
        return prevTab;
      }
    }
    return null;
  },
  
  tabs__next() {
    const nextTab = this.tabs__getNextTab();
    if (nextTab) {
      this.tabs__setValue(nextTab.value);
    }
  },
  
  tabs__prev() {
    const prevTab = this.tabs__getPrevTab();
    if (prevTab) {
      this.tabs__setValue(prevTab.value);
    }
  },
  
  tabs__first() {
    const firstTab = this.tabs__tabs.find(t => !t.disabled);
    if (firstTab) {
      this.tabs__setValue(firstTab.value);
    }
  },
  
  tabs__last() {
    const lastTab = [...this.tabs__tabs].reverse().find(t => !t.disabled);
    if (lastTab) {
      this.tabs__setValue(lastTab.value);
    }
  },
  
  // Keyboard navigation
  tabs__handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'ArrowDown') {
      event.preventDefault();
      this.tabs__next();
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowUp') {
      event.preventDefault();
      this.tabs__prev();
    } else if (event.key === 'Home') {
      event.preventDefault();
      this.tabs__first();
    } else if (event.key === 'End') {
      event.preventDefault();
      this.tabs__last();
    }
  }
}`
---

<div
  x-data={tabsData}
  class={cn('flex flex-col gap-2', className)}
  data-slot="tabs"
  x-bind:data-orientation="tabs__orientation"
  x-bind:data-value="tabs__value"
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
  value: string
  [key: string]: any
}

const { class: className, value, ...alpineProps } = Astro.props
---

<div
  x-data={`{ tabValue: '${value}' }`}
  role="tabpanel"
  data-slot="tabs-content"
  data-value={value}
  aria-labelledby={`tab-${value}`}
  x-show="tabs__isActive(tabValue)"
  x-transition:enter="transition-opacity duration-200"
  x-transition:enter-start="opacity-0"
  x-transition:enter-end="opacity-100"
  x-transition:leave="transition-opacity duration-200"
  x-transition:leave-start="opacity-100"
  x-transition:leave-end="opacity-0"
  class={cn('flex-1 outline-none', className)}
  x-bind:hidden="!tabs__isActive(tabValue)"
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
  loop?: boolean
  [key: string]: any
}

const { class: className, loop = true, ...alpineProps } = Astro.props
---

<div
  x-ref="list"
  role="tablist"
  data-slot="tabs-list"
  class={cn(
    'bg-gray-100 text-gray-600 inline-flex h-10 w-fit items-center justify-center rounded-lg p-1',
    'data-[orientation=vertical]:flex-col data-[orientation=vertical]:h-fit data-[orientation=vertical]:w-32',
    className
  )}
  x-bind:data-orientation="tabs__orientation"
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
  value: string
  disabled?: boolean
  asChild?: boolean

  [key: string]: any
}

const { class: className, value, asChild = false, disabled = false, ...alpineProps } = Astro.props
---

{
  asChild ? (
    <div
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      x-bind:disabled={`${disabled}`}
      class={className}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </div>
  ) : (
    <button
      x-data={`{ tabValue: '${value}' }`}
      role="tab"
      data-slot="tabs-trigger"
      data-value={value}
      id={`tab-${value}`}
      x-bind:aria-selected="tabs__isActive(tabValue).toString()"
      x-bind:tabindex="tabs__isActive(tabValue) ? '0' : '-1'"
      x-on:click="tabs__setValue(tabValue)"
      x-on:keydown="tabs__handleKeydown($event)"
      disabled={disabled}
      class={cn(
        'inline-flex h-[calc(100%-2px)] flex-1 items-center justify-center gap-1.5 rounded-md border border-transparent px-3 py-2 text-sm font-medium whitespace-nowrap transition-all focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:outline-none disabled:pointer-events-none disabled:opacity-50 cursor-pointer',
        'data-[state=active]:bg-white data-[state=active]:text-gray-900 data-[state=active]:shadow-sm data-[state=active]:border-gray-200',
        'data-[orientation=vertical]:w-full data-[orientation=vertical]:justify-start',
        className
      )}
      x-bind:data-state="tabs__isActive(tabValue) ? 'active' : 'inactive'"
      x-bind:data-orientation="tabs__orientation"
      {...alpineProps}
    >
      <slot />
    </button>
  )
}
```

Select a file to view its code

Loading more…

## Tabs: Build Dynamic, Interactive Collapsible Content

The Tabs is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Tabs?

The Tabs is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Tabs?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Tabs comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Tabs in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Tabs?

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

`npx uixblocks@latest add tabs`

Terminal

`pnpm dlx uixblocks@latest add tabs`

Terminal

`yarn dlx uixblocks@latest add tabs`