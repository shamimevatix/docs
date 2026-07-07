# Source: https://uixblocks-frontend.js.uxdx.cc/components/command

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Command

Browse Command components.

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

## 1\. Command Dialog

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-dialog`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 2\. Command in a Card

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-in-card`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 3\. Multiple Groups Command

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-multiple-groups`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 4\. Command with Status Indicators

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-status`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 5\. Command with Badges

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-badges`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 6\. Command with Descriptions

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-descriptions`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 7\. Command with Separators

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-separators`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 8\. Command with Icons and Shortcuts

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-icons-shortcuts`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 9\. Command with Shortcuts

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-shortcuts`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

## 10\. Command with Icons

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/command-with-icons`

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
  onOpenChange?: string
  filter?: string
  [key: string]: any
}

const {
  class: className,
  open = false,
  onOpenChange,
  filter = 'default',
  ...alpineProps
} = Astro.props

const defaultXData = `{
  command__open: ${open},
  command__search: '',
  command__items: [],
  command__filteredItems: [],
  command__activeIndex: 0,
  command__selectedValue: '',
  command__isMobile: window.innerWidth < 768,
  
  init() {
    this.command__init();
  },

  command__init() {
    this.command__updateIsMobile();
    window.addEventListener('resize', () => this.command__updateIsMobile());
    this.command__setupKeyboardShortcuts();
    this.command__updateFilteredItems();
  },
  
  command__updateIsMobile() {
    this.command__isMobile = window.innerWidth < 768;
  },
  
  command__toggle() {
    this.command__open = !this.command__open;
    this.command__dispatchOpenChange();
    if (this.command__open) {
      this.command__activeIndex = 0;
      this.command__search = '';
      this.command__updateFilteredItems();
      // Focus input when opened
      setTimeout(() => {
        const input = this.$refs.command?.querySelector('[data-slot="command-input"]');
        if (input) input.focus();
      }, 100);
    }
  },

  command__close() {
    this.command__open = false;
    this.command__dispatchOpenChange();
    this.command__search = '';
    this.command__activeIndex = 0;
  },
  
  command__openCommand() {
    this.command__open = true;
    this.command__dispatchOpenChange();
    this.command__activeIndex = 0;
    this.command__search = '';
    this.command__updateFilteredItems();
  },
  
  command__dispatchOpenChange() {
    ${onOpenChange ? `${onOpenChange}(this.command__open)` : ''}
  },

  command__isOpen() {
    return this.command__open;
  },
  
  command__setSearch(query) {
    this.command__search = query;
    this.command__updateFilteredItems();
  },
  
  command__getSearch() {
    return this.command__search;
  },
  
  command__registerItem(item) {
    if (!this.command__items) this.command__items = [];
    this.command__items.push(item);
    this.command__updateFilteredItems();
  },
  
  command__updateFilteredItems() {
    const search = this.command__search.toLowerCase();
    
    if (!search) {
      this.command__filteredItems = this.command__items || [];
    } else {
      this.command__filteredItems = (this.command__items || []).filter(item => {
        const searchText = (item.searchText || item.label || '').toLowerCase();
        const keywords = (item.keywords || '').toLowerCase();
        
        return searchText.includes(search) || keywords.includes(search);
      });
    }
    
    // Reset active index if it's out of bounds
    if (this.command__activeIndex >= this.command__filteredItems.length) {
      this.command__activeIndex = 0;
    }
  },
  
  command__selectItem(item) {
    this.command__selectedValue = item.value;
    this.command__close();
    this.command__dispatchSelect();
  },
  
  command__dispatchSelect() {
    this.$dispatch('command-select', { value: this.command__selectedValue });
  },
  
  command__setActiveIndex(index) {
    this.command__activeIndex = index;
  },
  
  command__getActiveIndex() {
    return this.command__activeIndex;
  },
  
  command__getActiveItem() {
    return this.command__filteredItems[this.command__activeIndex];
  },
  
  command__handleKeyboardNavigation(direction) {
    const items = this.command__filteredItems;
    if (items.length === 0) return;
    
    let newIndex = this.command__activeIndex;
    
    if (direction === 'up') {
      newIndex = newIndex > 0 ? newIndex - 1 : items.length - 1;
    } else if (direction === 'down') {
      newIndex = newIndex < items.length - 1 ? newIndex + 1 : 0;
    }
    
    this.command__setActiveIndex(newIndex);
    
    // Scroll active item into view
    setTimeout(() => {
      const activeItem = this.$refs.command?.querySelector('[data-active="true"]');
      if (activeItem) {
        activeItem.scrollIntoView({ block: 'nearest' });
      }
    }, 0);
  },
  
  command__setupKeyboardShortcuts() {
    // Global keyboard shortcuts (like Cmd+K)
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        this.command__toggle();
      }
    });
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="command"
  @keydown.escape="command__close"
  data-slot="command"
  class={cn('group/command relative', className)}
  {...alpineProps}
>
  <!-- Overlay -->
  <div
    x-show="command__isOpen()"
    x-transition:enter="transition ease-out duration-300"
    x-transition:enter-start="opacity-0"
    x-transition:enter-end="opacity-100"
    x-transition:leave="transition ease-in duration-200"
    x-transition:leave-start="opacity-100"
    x-transition:leave-end="opacity-0"
    class="fixed inset-0 z-50 bg-black/50"
    @click="command__close()"
    aria-hidden="true"
  >
  </div>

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
  x-show="command__filteredItems.length === 0"
  data-slot="command-empty"
  class={cn('py-6 text-center text-sm', className)}
  role="status"
  {...alpineProps}
>
  <slot>No results found.</slot>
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
  heading?: string
  [key: string]: any
}

const { class: className, heading, ...alpineProps } = Astro.props
---

<div
  data-slot="command-group"
  class={cn('overflow-hidden p-1 text-foreground', className)}
  role="group"
  {...alpineProps}
>
  {
    heading && (
      <div class="mb-1 px-2 py-1.5 text-xs font-medium text-muted-foreground">{heading}</div>
    )
  }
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
import { Search } from '@lucide/astro'

interface Props {
  class?: string
  placeholder?: string
  [key: string]: any
}

const { class: className, placeholder = 'Search commands...', ...alpineProps } = Astro.props
---

<div
  data-slot="command-input-wrapper"
  class="flex items-center border-b px-3"
  x-bind:class="{ 'border-b-0': command__filteredItems.length === 0 }"
>
  <Search class="mr-2 h-4 w-4 shrink-0 opacity-50" />
  <input
    data-slot="command-input"
    x-model="command__search"
    x-on:input="command__setSearch($event.target.value)"
    x-on:keydown.down.prevent="command__handleKeyboardNavigation('down')"
    x-on:keydown.up.prevent="command__handleKeyboardNavigation('up')"
    x-on:keydown.enter.prevent="command__filteredItems.length > 0 && command__selectItem(command__getActiveItem())"
    x-on:keydown.home.prevent="command__setActiveIndex(0)"
    x-on:keydown.end.prevent="command__setActiveIndex(command__filteredItems.length - 1)"
    class={cn(
      'flex h-11 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50',
      className
    )}
    type="text"
    placeholder={placeholder}
    autocomplete="off"
    autocorrect="off"
    autocapitalize="off"
    spellcheck="false"
    {...alpineProps}
  />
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
  label?: string
  keywords?: string
  disabled?: boolean
  shortcut?: string
  [key: string]: any
}

const {
  class: className,
  value,
  label,
  keywords = '',
  disabled = false,
  shortcut,
  ...alpineProps
} = Astro.props
---

<div
  x-data={`{
    itemValue: '${value}',
    itemLabel: '${label || ''}',
    itemKeywords: '${keywords}',
    itemDisabled: ${disabled},
    itemElement: null,
    
    init() {
      this.itemElement = this.$el;
      if (!this.itemLabel) {
        this.itemLabel = this.$el.textContent.trim();
      }
      // Register with correct structure for filtering
      this.command__registerItem({
        value: this.itemValue,
        label: this.itemLabel,
        searchText: this.itemLabel, // Add this for filtering
        keywords: this.itemKeywords,
        disabled: this.itemDisabled,
        element: this.itemElement
      });
    },
    
    isVisible() {
      if (!command__search) return true;
      const filtered = command__filteredItems || [];
      return filtered.some(item => item.value === this.itemValue);
    }
  }`}
  x-show="isVisible()"
  x-on:click="!itemDisabled && command__selectItem({ value: itemValue, label: itemLabel })"
  x-on:mouseenter="command__setActiveIndex(Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el))"
  x-bind:class="{ 
    'bg-accent text-accent-foreground': command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) && !itemDisabled,
    'opacity-50 cursor-not-allowed': itemDisabled,
    'cursor-pointer': !itemDisabled
  }"
  x-bind:data-active="command__getActiveIndex() === Array.from($el.parentNode.children).filter(el => el.style.display !== 'none').indexOf($el) ? 'true' : 'false'"
  x-bind:data-disabled="itemDisabled ? 'true' : 'false'"
  data-slot="command-item"
  class={cn(
    'relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-accent hover:text-accent-foreground',
    className
  )}
  role="option"
  x-bind:aria-selected="command__selectedValue === itemValue"
  x-bind:disabled="itemDisabled"
  tabindex="-1"
  {...alpineProps}
>
  <slot name="icon" />
  <span class="flex-1 truncate"><slot /></span>
  {
    shortcut && (
      <div class="ml-auto flex items-center gap-1">
        {shortcut.split(' ').map((key) => (
          <kbd class="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
            {key}
          </kbd>
        ))}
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
  [key: string]: any
}

const { class: className, ...alpineProps } = Astro.props
---

<div
  data-slot="command-list"
  class={cn('max-h-[300px] overflow-y-auto overflow-x-hidden p-2', className)}
  role="listbox"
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
  data-slot="command-separator"
  class={cn('-mx-1 my-1 h-px bg-muted', className)}
  role="separator"
  {...alpineProps}
>
</div>
<hr class="hidden" />
```

Select a file to view its code

Loading more…

## Command: Build Dynamic, Interactive Collapsible Content

The Command is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Command?

The Command is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Command?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Command comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Command in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Command?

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

`npx uixblocks@latest add command`

Terminal

`pnpm dlx uixblocks@latest add command`

Terminal

`yarn dlx uixblocks@latest add command`