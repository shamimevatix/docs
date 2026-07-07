# Source: https://uixblocks-frontend.js.uxdx.cc/components/carousel

![](https://uixblocks-frontend.js.uxdx.cc/scale.svg)

# Carousel

Browse Carousel components.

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

## 1\. Vertical Carousel

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-layout-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 2\. Timeline Navigation

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-nav-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 3\. Thumbnail Navigation

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-nav-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 4\. Hero Carousel

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-content-3`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 5\. Testimonials

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-content-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 6\. Product Showcase

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-content-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 7\. Responsive

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-multi-2`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 8\. Two Per View

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-multi-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 9\. Autoplay

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-autoplay-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

## 10\. Infinite Loop

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/carousel-loop-1`

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
interface Props {
  class?: string
  orientation?: 'horizontal' | 'vertical'
  align?: 'start' | 'center' | 'end'
  loop?: boolean
  autoplay?: number
  slidesPerView?: number | { sm?: number; md?: number; lg?: number }
  ariaLabel?: string
  [key: string]: any
}

const {
  class: className,
  orientation = 'horizontal',
  align = 'start',
  loop = false,
  autoplay = 0,
  slidesPerView = 1,
  ariaLabel = 'Carousel',
  ...alpineProps
} = Astro.props

const config =
  typeof slidesPerView === 'object' ? JSON.stringify(slidesPerView) : `{ all: ${slidesPerView} }`

const defaultXData = `{
  carousel__orientation: '${orientation}',
  carousel__slides: [],
  carousel__currentIndex: 0,
  carousel__slidesPerView: ${config},
  carousel__align: '${align}',
  carousel__loop: ${loop},
  carousel__autoplay: ${autoplay},
  carousel__isMobile: false,
  carousel__isMd: false,
  carousel__isLg: false,
  carousel__isDragging: false,
  carousel__startPos: 0,
  carousel__startOtherPos: 0,
  carousel__currentTranslate: 0,
  carousel__autoplayInterval: null,
  carousel__isTransitioning: false,
  carousel__cloneCount: 0,
  _resizeHandler: null,
  _resizeObserver: null,
  _axisLocked: null,
  _transitionEndHandler: null,

  // ─── Computed ────────────────────────────────────────────────────────────

  get carousel__canScrollPrev() {
    return this.carousel__loop || this.carousel__currentIndex > 0;
  },
  get carousel__canScrollNext() {
    const perView = this.carousel__getSlidesPerView();
    return this.carousel__loop || this.carousel__currentIndex < this.carousel__slides.length - perView;
  },

  // ─── Lifecycle ───────────────────────────────────────────────────────────

  init() { this.carousel__init(); },

  destroy() {
    if (this._resizeHandler) {
      window.removeEventListener('resize', this._resizeHandler);
      this._resizeHandler = null;
    }
    if (this._resizeObserver) {
      this._resizeObserver.disconnect();
      this._resizeObserver = null;
    }
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  _debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  },

  // ─── Infinite cloning ────────────────────────────────────────────────────
  //
  // Layout after cloning (cloneCount = perView, e.g. 1):
  //   [ clone-last ] [ slide-0 ] [ slide-1 ] [ slide-2 ] [ clone-first ]
  //   index:   0          1           2           3             4
  //
  // Start at currentIndex = cloneCount (slide-0).
  // Going prev from index 1 → animate to index 0 (clone-last) → snap to 3.
  // Going next from index 3 → animate to index 4 (clone-first) → snap to 1.

  carousel__injectClones() {
    if (!this.carousel__loop) return;

    const content    = this.$refs.content;
    const perView    = this.carousel__getSlidesPerView();
    const cloneCount = perView;
    this.carousel__cloneCount = cloneCount;

    const realItems = Array.from(
      content.querySelectorAll('[data-slot="carousel-item"]:not([data-clone])')
    );
    const total = realItems.length;
    if (total === 0) return;

    // Prepend: clone last N slides (maintains visual order)
    for (let i = cloneCount - 1; i >= 0; i--) {
      const clone = realItems[(total - cloneCount + i) % total].cloneNode(true);
      clone.setAttribute('data-clone', 'prepend');
      clone.setAttribute('aria-hidden', 'true');
      content.insertBefore(clone, content.firstChild);
    }

    // Append: clone first N slides
    for (let i = 0; i < cloneCount; i++) {
      const clone = realItems[i % total].cloneNode(true);
      clone.setAttribute('data-clone', 'append');
      clone.setAttribute('aria-hidden', 'true');
      content.appendChild(clone);
    }

    this.carousel__currentIndex = cloneCount;
  },

  carousel__init() {
    this.$nextTick(() => {
      this.carousel__updateBreakpoints();

      if (this.carousel__loop) this.carousel__injectClones();

      this.carousel__updateSlides();
      this._applyTransformInstant();

      this._resizeHandler = this._debounce(() => this.carousel__updateBreakpoints(), 150);
      window.addEventListener('resize', this._resizeHandler);

      if (window.ResizeObserver && this.$refs.viewport) {
        this._resizeObserver = new ResizeObserver(
          this._debounce(() => {
            this.carousel__updateSlides();
            this._applyTransformInstant();
          }, 100)
        );
        this._resizeObserver.observe(this.$refs.viewport);
      }

      if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
    });
  },

  carousel__updateBreakpoints() {
    this.carousel__isMobile = window.innerWidth < 768;
    this.carousel__isMd    = window.innerWidth >= 768 && window.innerWidth < 1024;
    this.carousel__isLg    = window.innerWidth >= 1024;
    this.carousel__updateSlides();
    this._applyTransformInstant();
  },

  carousel__updateSlides() {
    this.carousel__slides = Array.from(
      this.$el.querySelectorAll('[data-slot="carousel-item"]')
    );
  },

  // Reactive getter — Alpine tracks this automatically, so x-for re-renders
  // when carousel__slides changes (e.g. after clones are injected on init).
  get carousel__realSlideCount() {
    return this.carousel__slides.filter(s => !s.hasAttribute('data-clone')).length;
  },

  carousel__getSlidesPerView() {
    if (this.carousel__isLg) return this.carousel__slidesPerView.lg || this.carousel__slidesPerView.all || 1;
    if (this.carousel__isMd) return this.carousel__slidesPerView.md || this.carousel__slidesPerView.all || 1;
    return this.carousel__slidesPerView.sm || this.carousel__slidesPerView.all || 1;
  },

  get carousel__perView() { return this.carousel__getSlidesPerView(); },

  get carousel__realIndex() {
    if (!this.carousel__loop) return this.carousel__currentIndex;
    const real = this.carousel__realSlideCount;
    return ((this.carousel__currentIndex - this.carousel__cloneCount) % real + real) % real;
  },

  // ─── Transform helpers ───────────────────────────────────────────────────
  //
  // IMPORTANT: We drive transform entirely via imperative style writes.
  // We do NOT use x-bind:style for transform — that reactive path fights
  // with the instant-snap and causes the snatch. CarouselContent's
  // x-bind:style is intentionally left in place for backward compatibility
  // but our direct el.style.transform always wins (inline > reactive binding
  // when both target the same property via style attribute).

  _calcTranslate(index) {
    const slide = this.carousel__slides[index];
    if (!slide || !this.$refs.viewport) return this.carousel__currentTranslate;

    const isH           = this.carousel__orientation === 'horizontal';
    const containerSize = isH ? this.$refs.viewport.offsetWidth  : this.$refs.viewport.offsetHeight;
    const slideSize     = isH ? slide.offsetWidth                : slide.offsetHeight;
    const perView       = this.carousel__getSlidesPerView();

    let offset = 0;
    if      (this.carousel__align === 'center') offset = (containerSize - slideSize * perView) / 2;
    else if (this.carousel__align === 'end')    offset = containerSize - slideSize * perView;

    return -(index * slideSize) + offset;
  },

  // Animated move (normal navigation & drag settle)
  _applyTransformAnimated(index) {
    const translate = this._calcTranslate(index);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    // Clear any inline transition override so the Tailwind class takes effect
    el.style.transition = '';
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
  },

  // Instant snap — zero flash, zero snatch.
  // 1. Write transition:none  2. Force reflow  3. Write new transform  4. Remove transition:none
  // The forced reflow (void el.offsetWidth) commits step 1 to the browser
  // before step 3, guaranteeing no animation plays.
  _applyTransformInstant(index) {
    const idx       = (index !== undefined) ? index : this.carousel__currentIndex;
    const translate = this._calcTranslate(idx);
    this.carousel__currentTranslate = translate;
    const el  = this.$refs.content;
    const dir = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    el.style.transition = 'none';
    void el.offsetWidth;                                          // force reflow
    el.style.transform  = 'translate' + dir + '(' + translate + 'px)';
    void el.offsetWidth;                                          // commit transform
    el.style.transition = '';
  },

  // ─── Navigation ──────────────────────────────────────────────────────────

  carousel__next() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollNext)  return;
    this.carousel__currentIndex += 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  carousel__prev() {
    if (this.carousel__isTransitioning) return;
    if (!this.carousel__canScrollPrev)  return;
    this.carousel__currentIndex -= 1;
    this._applyTransformAnimated(this.carousel__currentIndex);
    if (this.carousel__loop) this._scheduleLoopSnap();
  },

  // After animating to a clone, listen for transitionend then snap.
  _scheduleLoopSnap() {
    const real      = this.carousel__realSlideCount;
    const cc        = this.carousel__cloneCount;
    const firstReal = cc;
    const lastReal  = cc + real - 1;
    const cur       = this.carousel__currentIndex;

    if (cur >= firstReal && cur <= lastReal) return; // still on a real slide

    let snapTo;
    if (cur > lastReal) {
      snapTo = firstReal + ((cur - lastReal - 1) % real);
    } else {
      snapTo = lastReal  - ((firstReal - cur - 1) % real);
    }

    this.carousel__isTransitioning = true;

    const el = this.$refs.content;

    // Clean up any leftover listener from a rapid click
    if (this._transitionEndHandler) {
      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;
    }

    this._transitionEndHandler = (e) => {
      // Only react to the transform transition, not others (e.g. opacity)
      if (e.propertyName !== 'transform') return;

      el.removeEventListener('transitionend', this._transitionEndHandler);
      this._transitionEndHandler = null;

      this.carousel__currentIndex = snapTo;
      this._applyTransformInstant(snapTo);    // <- zero snatch guaranteed here

      this.carousel__isTransitioning = false;
    };

    el.addEventListener('transitionend', this._transitionEndHandler);
  },

  carousel__scrollNext() { this.carousel__next(); },
  carousel__scrollPrev() { this.carousel__prev(); },

  carousel__goTo(realIndex) {
    if (this.carousel__isTransitioning) return;
    const target = this.carousel__loop ? realIndex + this.carousel__cloneCount : realIndex;
    this.carousel__currentIndex = target;
    this._applyTransformAnimated(target);
  },

  // Back-compat alias
  carousel__updateTransform() { this._applyTransformInstant(); },

  // ─── Drag ────────────────────────────────────────────────────────────────

  _getEventPos(event, axis) {
    const isTouch        = event.touches        && event.touches.length        > 0;
    const isChangedTouch = event.changedTouches && event.changedTouches.length > 0;
    if (isTouch)        return axis === 'x' ? event.touches[0].pageX        : event.touches[0].pageY;
    if (isChangedTouch) return axis === 'x' ? event.changedTouches[0].pageX : event.changedTouches[0].pageY;
    return axis === 'x' ? event.pageX : event.pageY;
  },

  carousel__onDragStart(event) {
    if (this.carousel__isTransitioning) return;
    this.carousel__isDragging    = true;
    this._axisLocked             = null;
    this.carousel__startPos      = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    this.carousel__startOtherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');
    this.$refs.content.style.transition = 'none';
    this.carousel__pauseAutoplay();
  },

  carousel__onDragMove(event) {
    if (!this.carousel__isDragging) return;

    const mainPos  = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const otherPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'y') : this._getEventPos(event, 'x');

    if (!this._axisLocked) {
      const md = Math.abs(mainPos  - this.carousel__startPos);
      const od = Math.abs(otherPos - this.carousel__startOtherPos);
      this._axisLocked = md >= od ? 'main' : 'other';
    }

    if (this._axisLocked === 'other') {
      this.carousel__isDragging = false;
      this.$refs.content.style.transition = '';
      return;
    }

    const delta = mainPos - this.carousel__startPos;
    const dir   = this.carousel__orientation === 'horizontal' ? 'X' : 'Y';
    this.$refs.content.style.transform =
      'translate' + dir + '(' + (this.carousel__currentTranslate + delta) + 'px)';
  },

  carousel__onDragEnd(event) {
    if (!this.carousel__isDragging) return;
    this.carousel__isDragging = false;

    const currentPos = this.carousel__orientation === 'horizontal'
      ? this._getEventPos(event, 'x') : this._getEventPos(event, 'y');
    const delta = currentPos - this.carousel__startPos;

    const slide     = this.carousel__slides[this.carousel__currentIndex];
    const slideSize = slide
      ? (this.carousel__orientation === 'horizontal' ? slide.offsetWidth : slide.offsetHeight)
      : 0;

    // Re-enable transition before calling nav so the settle is animated
    this.$refs.content.style.transition = '';
    this._axisLocked = null;

    if (Math.abs(delta) > slideSize * 0.2) {
      delta > 0 ? this.carousel__prev() : this.carousel__next();
    } else {
      this._applyTransformAnimated(this.carousel__currentIndex);
    }

    if (this.carousel__autoplay > 0) this.carousel__startAutoplay();
  },

  // ─── Keyboard ────────────────────────────────────────────────────────────

  carousel__handleKeydown(event) {
    const key1 = this.carousel__orientation === 'horizontal' ? 'ArrowLeft'  : 'ArrowUp';
    const key2 = this.carousel__orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if      (event.key === key1) { event.preventDefault(); this.carousel__prev(); }
    else if (event.key === key2) { event.preventDefault(); this.carousel__next(); }
  },

  // ─── Autoplay ────────────────────────────────────────────────────────────

  carousel__startAutoplay() {
    if (this.carousel__autoplayInterval) clearInterval(this.carousel__autoplayInterval);
    this.carousel__autoplayInterval = setInterval(() => {
      if (!this.carousel__isDragging && !this.carousel__isTransitioning) this.carousel__next();
    }, this.carousel__autoplay);
  },

  carousel__pauseAutoplay() {
    if (this.carousel__autoplayInterval) {
      clearInterval(this.carousel__autoplayInterval);
      this.carousel__autoplayInterval = null;
    }
  },

  carousel__resumeAutoplay() {
    if (this.carousel__autoplay > 0 && !this.carousel__autoplayInterval) {
      this.carousel__startAutoplay();
    }
  },

  // ─── Public API ──────────────────────────────────────────────────────────

  carousel__getApi() {
    return {
      scrollPrev:    () => this.carousel__prev(),
      scrollNext:    () => this.carousel__next(),
      scrollTo:      (i) => this.carousel__goTo(i),
      canScrollPrev: this.carousel__canScrollPrev,
      canScrollNext: this.carousel__canScrollNext,
      selectedIndex: this.carousel__realIndex,
      slideCount:    this.carousel__realSlideCount,
    };
  }
}`
---

<div
  x-data={defaultXData}
  x-ref="root"
  x-init="carousel__init()"
  x-on:keydown="carousel__handleKeydown"
  x-on:mouseenter="carousel__pauseAutoplay()"
  x-on:mouseleave="carousel__resumeAutoplay()"
  class={cn('relative', className)}
  role="region"
  aria-label={ariaLabel}
  aria-roledescription="carousel"
  data-slot="carousel"
  x-bind:data-orientation="carousel__orientation"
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

<div x-ref="viewport" class="overflow-hidden" data-slot="carousel-viewport">
  <div
    x-ref="content"
    x-on:mousedown.prevent="!carousel__isMobile && carousel__onDragStart($event)"
    x-on:mousemove.passive="!carousel__isMobile && carousel__onDragMove($event)"
    x-on:mouseup.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:mouseleave.window="!carousel__isMobile && carousel__onDragEnd($event)"
    x-on:touchstart.passive="carousel__onDragStart($event)"
    x-on:touchmove.passive="carousel__onDragMove($event)"
    x-on:touchend="carousel__onDragEnd($event)"
    class={cn('flex transition-transform duration-300 ease-out', className)}
    x-bind:class="{
      '-ml-4': carousel__orientation === 'horizontal',
      '-mt-4 flex-col': carousel__orientation === 'vertical'
    }"
    data-slot="carousel-content"
    {...alpineProps}
  >
    <slot />
  </div>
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
  variant?: 'dots' | 'timeline' | 'numbers' | 'thumbnails' | 'progress' | 'lines' | 'custom'
  position?: 'bottom' | 'top' | 'left' | 'right'
  dotSize?: 'sm' | 'md' | 'lg'
  activeClass?: string
  inactiveClass?: string
}

const {
  class: className,
  variant = 'dots',
  position = 'bottom',
  dotSize = 'md',
  activeClass = 'bg-blue-600',
  inactiveClass = 'bg-gray-300',
  ...alpineProps
} = Astro.props

// When borderColor is provided we drive colors via Alpine x-bind:style objects
// so arbitrary hex values work — Tailwind JIT cannot scan strings inside Alpine expressions.

const sizeClasses = {
  sm: 'gap-1.5',
  md: 'gap-2',
  lg: 'gap-3',
}

const positionClasses = {
  bottom: 'flex-row',
  top: 'flex-row',
  left: 'flex-col',
  right: 'flex-col',
}

// Dot size classes
const dotSizeClasses = {
  dots: {
    sm: { inactive: 'size-2', active: 'size-2.5' },
    md: { inactive: 'size-2.5', active: 'size-3' },
    lg: { inactive: 'size-3', active: 'size-4' },
  },
  timeline: {
    sm: 'size-6 text-xs',
    md: 'size-8 text-sm',
    lg: 'size-10 text-base',
  },
  numbers: {
    sm: 'px-2 py-1 text-xs',
    md: 'px-3 py-1.5 text-sm',
    lg: 'px-4 py-2 text-base',
  },
  thumbnails: {
    sm: 'size-12',
    md: 'size-16',
    lg: 'size-20',
  },
  progress: {
    sm: 'h-[3px]',
    md: 'h-1',
    lg: 'h-2',
  },
  lines: {
    sm: { inactive: 'h-1 w-6', active: 'h-1 w-12' },
    md: { inactive: 'h-1 w-8', active: 'h-1 w-16' },
    lg: { inactive: 'h-1.5 w-10', active: 'h-1.5 w-20' },
  },
}

// ─── Key changes explained ────────────────────────────────────────────────────
//
// Problem: carousel__slides includes cloned DOM nodes when loop=true.
//          carousel__currentIndex is a DOM index offset by cloneCount.
//
// Fix (applied to every variant):
//   1. Loop source  → Array.from({ length: carousel__realSlideCount })
//      This gives exactly N items for N real slides, ignoring clones.
//
//   2. Active check → carousel__realIndex  (already computed in Carousel.astro
//      as (currentIndex - cloneCount) % realCount, normalised to 0…N-1)
//      Works identically when loop=false because realIndex === currentIndex then.
//
//   3. Click handler → carousel__goTo(index)  — unchanged.
//      carousel__goTo already adds cloneCount offset internally when loop=true,
//      so passing the real index (0…N-1) is correct in both modes.
//
//   4. x-show filter → removed.  We're iterating the exact right count already.
//
//   5. Progress bar  → uses carousel__realIndex and carousel__realSlideCount
//      so the width percentage is correct in loop mode.
//
//   6. Timeline track connector x-show → uses carousel__realSlideCount - 1.
//      Timeline active fill also switched to carousel__realIndex.
// ─────────────────────────────────────────────────────────────────────────────
---

<div
  class={cn(
    'flex items-center justify-center',
    sizeClasses[dotSize],
    positionClasses[position],
    className
  )}
  data-slot="carousel-nav"
  data-variant={variant}
  {...alpineProps}
>
  {variant === 'custom' && <slot />}

  {
    variant === 'dots' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn('rounded-full transition-all border duration-300 cursor-pointer')}
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.dots[dotSize].active} ${activeClass}' : '${dotSizeClasses.dots[dotSize].inactive} ${inactiveClass}'`}
          type="button"
        />
      </template>
    )
  }

  {
    variant === 'timeline' && (
      <div class="flex items-center w-full max-w-md">
        <template
          x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
          x-bind:key="index"
        >
          <div class="flex items-center flex-1">
            <button
              x-on:click="carousel__goTo(index)"
              x-bind:aria-label="'Go to slide ' + (index + 1)"
              x-bind:aria-current="index === carousel__realIndex"
              class={cn(
                'relative z-10 flex items-center justify-center rounded-full transition-all duration-300 font-medium cursor-pointer',
                dotSizeClasses.timeline[dotSize]
              )}
              x-bind:class={`index <= carousel__realIndex ? 'text-white ring-4 ring-blue-100 ${activeClass} scale-110' : 'bg-gray-200 text-gray-600 hover:bg-gray-300 ${inactiveClass}'`}
              type="button"
            >
              <span x-text="index + 1" />
            </button>
            {/* Show connector line between dots, not after the last one */}
            <div
              x-show="index < carousel__realSlideCount - 1"
              class="carousel__timeline_track flex-1 h-1 mx-1 transition-colors duration-300"
              x-bind:class="index < carousel__realIndex ? 'bg-blue-600' : 'bg-gray-200'"
            />
          </div>
        </template>
      </div>
    )
  }

  {
    variant === 'numbers' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg font-semibold transition-all duration-300 cursor-pointer',
            dotSizeClasses.numbers[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'text-white ${activeClass}' : 'hover:bg-gray-300 ${inactiveClass}'`}
          type="button"
        >
          <span x-text="index + 1" />
        </button>
      </template>
    )
  }

  {
    variant === 'thumbnails' && (
      // For thumbnails we need the actual real slide DOM nodes to grab src/thumbnail.
      // carousel__slides includes clones, so we slice out only the real ones:
      // real slides start at index cloneCount and end before the appended clones.
      <template
        x-for="(slide, index) in carousel__slides.slice(carousel__cloneCount, carousel__cloneCount + carousel__realSlideCount)"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class={cn(
            'rounded-lg overflow-hidden transition-all duration-300 border-2 cursor-pointer',
            dotSizeClasses.thumbnails[dotSize]
          )}
          x-bind:class={`index === carousel__realIndex ? 'border-blue-600 ring-2 ring-blue-200 ${activeClass}' : 'border-gray-300 hover:border-gray-400 opacity-60 hover:opacity-100 ${inactiveClass}'`}
          type="button"
        >
          <img
            x-bind:src="slide.dataset.thumbnail || slide.querySelector('img')?.src || ''"
            x-bind:alt="'Thumbnail ' + (index + 1)"
            class="w-full h-full object-cover"
          />
        </button>
      </template>
    )
  }

  {
    variant === 'progress' && (
      <div class="w-full max-w-full">
        <div
          class={cn(
            'bg-gray-200 rounded-full overflow-hidden',
            inactiveClass,
            dotSizeClasses.progress[dotSize]
          )}
        >
          <div
            class={cn('h-full bg-gray-600 transition-all duration-300 rounded-full', activeClass)}
            x-bind:style="`width: ${((carousel__realIndex + 1) / carousel__realSlideCount) * 100}%`"
          />
        </div>
      </div>
    )
  }

  {
    variant === 'lines' && (
      <template
        x-for="(_, index) in Array.from({ length: carousel__realSlideCount })"
        x-bind:key="index"
      >
        <button
          x-on:click="carousel__goTo(index)"
          x-bind:aria-label="'Go to slide ' + (index + 1)"
          x-bind:aria-current="index === carousel__realIndex"
          class="rounded-full transition-all duration-300 cursor-pointer"
          x-bind:class={`index === carousel__realIndex ? '${dotSizeClasses.lines[dotSize].active} ${activeClass}' : '${dotSizeClasses.lines[dotSize].inactive} ${inactiveClass} hover:${inactiveClass}'`}
          type="button"
        />
      </template>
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
  class={cn('min-w-0 shrink-0 grow-0 basis-full', className)}
  x-bind:class="{
    'pl-4': carousel__orientation === 'horizontal',
    'pt-4': carousel__orientation === 'vertical'
  }"
  role="group"
  aria-roledescription="slide"
  x-bind:aria-label="`slide ${carousel__slides.indexOf($el) + 1} of ${carousel__slides.length}`"
  data-slot="carousel-item"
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
import { ChevronRight } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollNext()"
  x-bind:disabled="!carousel__canScrollNext"
  data-slot="carousel-next"
  class={cn(
    'absolute rounded-full flex items-center justify-center bg-white border border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -right-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-bottom-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Next slide"
  {...alpineProps}
>
  <slot>
    <ChevronRight class={cn('size-4', iconClass)} />
  </slot>
</button>
```

```
---
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
import { ChevronLeft } from '@lucide/astro'

interface Props {
  class?: string
  variant?: 'outline' | 'ghost' | 'default'
  size?: 'sm' | 'md' | 'lg' | 'icon'
  iconClass?: string
  [key: string]: any
}

const {
  class: className,
  variant = 'outline',
  size = 'icon',
  iconClass,
  ...alpineProps
} = Astro.props
---

<button
  x-on:click="carousel__scrollPrev()"
  x-bind:disabled="!carousel__canScrollPrev"
  data-slot="carousel-previous"
  class={cn(
    'absolute rounded-full bg-white border flex items-center justify-center border-gray-300 shadow-sm hover:bg-gray-50 cursor-pointer',
    size === 'icon' ? 'size-8' : size === 'sm' ? 'size-6' : size === 'lg' ? 'size-10' : 'size-8',
    'disabled:opacity-50 disabled:pointer-events-none',
    className
  )}
  x-bind:class="{
    'top-1/2 -left-12 -translate-y-1/2': carousel__orientation === 'horizontal',
    '-top-12 left-1/2 -translate-x-1/2 rotate-90': carousel__orientation === 'vertical'
  }"
  type="button"
  aria-label="Previous slide"
  {...alpineProps}
>
  <slot>
    <ChevronLeft class={cn('size-4', iconClass)} />
  </slot>
</button>
```

Select a file to view its code

Loading more…

## Carousel: Build Dynamic, Interactive Collapsible Content

The Carousel is a flexible and highly customizable component designed for creating collapsible content panels. Perfect for use cases like FAQs, product details, and menus, it allows users to easily toggle content visibility while maintaining a smooth, animated user experience. Styled with Tailwind CSS, this provides developers with complete flexibility to design according to their needs.

## What is Carousel?

The Carousel is a component that enables the creation of collapsible sections in your UI. It supports both single and multi-item expansion and is fully accessible, making it a powerful tool for dynamic content display.

## Why Use Carousel?

Accessibility-Compliant: Ensures a smooth user experience for all users by following WAI-ARIA guidelines. Complete Customization: With no predefined styles, the component can be fully customized. Smooth Transitions: Built-in animations provide seamless transitions. Keyboard Accessible: Supports full keyboard navigation.

## Features

The Carousel comes packed with a rich set of features designed to streamline your development workflow. It offers single and multi-item expansion modes, allowing you to control how many sections can be open simultaneously. The component is fully keyboard accessible, supporting arrow keys, Enter, and Space for navigation. It follows WAI-ARIA best practices for accessibility, ensuring an inclusive experience for all users. With smooth CSS-based animations, collapsible sections open and close seamlessly. The component is unstyled by default, giving you complete control over the look and feel using Tailwind CSS utility classes. It also supports custom icons for trigger buttons, RTL layouts, and dynamic content rendering.

## Production Tips

When using the Carousel in production, consider lazy-loading content inside panels to improve initial page load performance. Use the single expansion mode for FAQ sections to keep the UI clean, and multi expansion mode for settings or filter panels where users need to compare content across sections. Always provide meaningful headings for each trigger to improve SEO and accessibility. Test keyboard navigation thoroughly to ensure a smooth tab order. If rendering large amounts of content inside panels, consider using virtual scrolling or pagination within the panel to maintain performance. For animated transitions, use CSS transforms instead of height animations to avoid layout thrashing and achieve smoother 60fps animations.

## Frequently Asked Questions

What is Carousel?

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

`npx uixblocks@latest add carousel`

Terminal

`pnpm dlx uixblocks@latest add carousel`

Terminal

`yarn dlx uixblocks@latest add carousel`