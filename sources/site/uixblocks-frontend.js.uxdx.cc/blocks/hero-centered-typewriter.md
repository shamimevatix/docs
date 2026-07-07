# Source: https://uixblocks-frontend.js.uxdx.cc/blocks/hero-centered-typewriter

# Hero Centered Typewriter

Free

Centered hero with animated typewriter headline.

 

Preview Code

### CLI Command

pnpm npm yarn bun

CLI V3

`pnpm dlx shadcn@latest add @uixblocks-astro/hero-centered-typewriter`

```
---
import type { HeroConfigBlock } from "@/cms/src/payload-types";
import Media from "@/components/Media/Media.astro";
import Button from "@/components/ui/button/Button.astro";
import Card from "@/components/ui/card/Card.astro";
import CardContent from "@/components/ui/card/CardContent.astro";
import HeroShowcase from "./HeroShowcase.astro";
import type { HeroShowcaseConfig } from "./HeroShowcase.astro";
import HeroMedia from "./HeroMedia.astro";
import type { HeroMediaConfig } from "./HeroMedia.astro";
import { ArrowRight, Play, Star, Download, Sparkles, Rocket, Flame } from "@lucide/astro";

export type { HeroConfigBlock };

interface Props {
  config: HeroConfigBlock;
}

const { config } = Astro.props;
const layout = config.layout ?? "centered";
const bg = config.bg ?? "gradient-dots";
const bgImg = config.bgImg;
const bgVid = config.bgVid;
const overlay = config.overlay ?? 0.4;
const headline = config.headline ?? "Build something amazing";
const anim = config.anim ?? "none";
const typed = config.typed;
const rotWords = config.rotWords;
const counter = config.counter;
const subtitle = config.subtitle ?? "";
const badge = config.badge;
const ctaMain = config.ctaMain;
const ctaAlt = config.ctaAlt;
const proof = config.proof;
const checks = config.checks;
const showcase = config.showcase;
const media = config.media;
const floats = config.floats ?? [];
const scrollHint = config.scrollHint ?? false;
const parallax = config.parallax ?? false;
const stats = config.stats;
const form = config.form;
const count = config.count;
const logoRow = config.logoRow;
const trust = config.trust;
const direction = config.dir ?? "ltr";
const containerClass = config.cssClass;

const typedWords = typed?.map((t) => t.word) ?? [];
const rotatingWords = rotWords?.map((r) => r.word) ?? [];

const counterCfg = counter
  ? {
      target: counter.target ?? 100,
      prefix: counter.prefix ?? "",
      suffix: counter.suffix ?? "",
      duration: counter.durMs ?? 2000,
    }
  : undefined;

const bgVidSrc = typeof bgVid?.file === "object" && bgVid.file ? bgVid.file.url : undefined;
const bgVidPoster = typeof bgVid?.poster === "object" && bgVid.poster ? bgVid.poster.url : undefined;

const isDark = bg === "dark";
const isSplit = layout === "split" || layout === "split-reverse" || layout === "sidebar";
const isSplitReverse = layout === "split-reverse";
const isFullWidth = layout === "full-width";
const isFullScreen = layout === "full-screen";
const isSidebar = layout === "sidebar";

const hasTypewriter = anim === "typewriter";
const hasFadeWords = anim === "fade-words";
const hasSlideUp = anim === "slide-up";
const hasGradientText = anim === "gradient-text";
const hasCounter = anim === "counter";
const hasGlitch = anim === "glitch";

const needsAlpine =
  anim !== "none" ||
  scrollHint ||
  parallax ||
  floats.length > 0 ||
  hasCounter ||
  !!count;

const typedWordsJson = JSON.stringify(typedWords);
const rotatingWordsJson = JSON.stringify(rotatingWords);

const hasShowcase = showcase != null;
const hasMedia = media != null;
const hasRightContent = hasShowcase || hasMedia;

const needsScroll = parallax || scrollHint || floats.length > 0;

const textColors = isDark
  ? { heading: "text-white", sub: "text-neutral-300", muted: "text-neutral-400", check: "text-neutral-300" }
  : { heading: "text-neutral-900", sub: "text-muted-foreground", muted: "text-muted-foreground", check: "text-muted-foreground" };

const badgeStyles: Record<string, string> = {
  default: `border-border bg-background ${isDark ? "text-neutral-300" : "text-muted-foreground"}`,
  release: "border-primary/20 bg-primary/5 text-primary font-semibold tracking-widest uppercase",
  brand: "border-primary/30 bg-primary/10 text-primary",
  outline: `border-border bg-transparent ${isDark ? "text-neutral-300" : "text-neutral-600"}`,
};

const floatIconSvgs: Record<string, string> = {
  check: '<polyline points="20 6 9 17 4 12" />',
  download: '<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><polyline points="7 10 12 15 17 10" /><line x1="12" y1="15" x2="12" y2="3" />',
  zap: '<path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z" />',
  bolt: '<path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z" />',
  star: '<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />',
  heart: '<path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z" />',
  trophy: '<path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6" /><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18" /><path d="M4 22h16" /><path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22" /><path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22" /><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z" />',
  "trending-up": '<polyline points="22 7 13.5 15.5 8.5 10.5 2 17" /><polyline points="16 7 22 7 22 13" />',
};

const floatBgMap: Record<string, { bg: string; color: string }> = {
  default: { bg: "bg-primary/10", color: "text-primary" },
  success: { bg: "bg-green-500/10", color: "text-green-600" },
  brand: { bg: "bg-primary/10", color: "text-primary" },
  warning: { bg: "bg-orange-500/10", color: "text-orange-600" },
};

const mediaCfg: HeroMediaConfig | undefined = media
  ? {
      type: media.kind ?? "image",
      src: media.url ?? (typeof media.file === "object" && media.file ? media.file.url ?? "" : ""),
      alt: typeof media.file === "object" && media.file ? media.file.alt ?? "" : "",
      poster: typeof media.poster === "object" && media.poster ? media.poster.url ?? undefined : undefined,
      autoplay: media.auto ?? true,
      loop: media.loop ?? true,
      muted: media.muted ?? true,
    }
  : undefined;

const showcaseCfg: HeroShowcaseConfig | undefined = showcase
  ? {
      type: showcase.kind ?? "browser-mockup",
      url: showcase.url ?? undefined,
      image:
        typeof showcase.img === "object" && showcase.img
          ? { src: showcase.img.url ?? "", alt: showcase.img.alt ?? "" }
          : undefined,
      cards: showcase.cards?.map((c) => ({
        color: c.color ?? undefined,
        icon: c.icon ?? undefined,
        label: c.label,
        subtitle: c.subtitle ?? undefined,
        count: c.count ?? undefined,
      })),
      installCommand: showcase.cmd ?? undefined,
      categories: showcase.cats?.map((c) => ({
        color: c.color ?? "primary",
        icon: c.icon ?? "LayoutDashboard",
        label: c.label,
        count: c.count ?? "",
        title: c.title ?? "",
        description: c.about ?? "",
      })),
      codeSnippet: showcase.code ?? undefined,
      language: showcase.lang ?? undefined,
    }
  : undefined;

const formCfg = form
  ? {
      fields:
        form.flds?.map((f) => ({
          type: (f.kind ?? "text") as "text" | "email" | "tel" | "url",
          name: f.name,
          placeholder: f.ph,
          label: f.label ?? undefined,
        })) ?? [],
      submitLabel: form.btnLbl ?? "Submit",
      action: form.action ?? undefined,
      hint: form.hint ?? undefined,
    }
  : undefined;

const countdownCfg = count
  ? {
      targetDate: count.target ?? "",
      labels: {
        days: count.lbls?.days ?? "Days",
        hours: count.lbls?.hours ?? "Hours",
        minutes: count.lbls?.mins ?? "Min",
        seconds: count.lbls?.secs ?? "Sec",
      },
    }
  : undefined;

let heroData: string | undefined;
if (needsAlpine) {
  const parts: string[] = [];

  if (hasTypewriter)
    parts.push(
      `hero__words: ${typedWordsJson}, hero__currentWord: 0, hero__currentChar: 0, hero__isDeleting: false, hero__typedText: '', hero__speed: 80, hero__pause: 1800,`,
    );
  if (hasFadeWords) parts.push(`hero__rwords: ${rotatingWordsJson}, hero__ractive: 0,`);
  if (hasSlideUp) parts.push(`hero__slideVisible: false,`);
  if (hasCounter) {
    const cfg = counterCfg ?? { target: 100, prefix: "", suffix: "", duration: 2000 };
    parts.push(
      `hero__countVal: 0, hero__countTarget: ${cfg.target}, hero__countPrefix: '${cfg.prefix}', hero__countSuffix: '${cfg.suffix}', hero__countDuration: ${cfg.duration},`,
    );
  }
  if (hasGlitch) parts.push(`hero__glitchActive: false,`);
  if (needsScroll) parts.push("hero__scrollY: 0,");
  if (scrollHint) parts.push("hero__indicatorVisible: true,");
  if (floats.length > 0) parts.push("hero__cardsVisible: false,");
  if (countdownCfg) {
    parts.push(
      `hero__cdTarget: new Date('${countdownCfg.targetDate}').getTime(), hero__cdDays: 0, hero__cdHours: 0, hero__cdMins: 0, hero__cdSecs: 0, hero__cdLabels: ${JSON.stringify(countdownCfg.labels)},`,
    );
  }

  const initLines: string[] = [];
  if (hasTypewriter) initLines.push("this.hero__tick();");
  if (hasFadeWords)
    initLines.push(
      "setInterval(() => { this.hero__ractive = (this.hero__ractive + 1) % this.hero__rwords.length; }, 2500);",
    );
  if (hasSlideUp) initLines.push("$nextTick(() => { this.hero__slideVisible = true; });");
  if (hasCounter)
    initLines.push(
      "const start = performance.now(); const step = (now) => { const elapsed = now - start; const progress = Math.min(elapsed / this.hero__countDuration, 1); const eased = 1 - Math.pow(1 - progress, 3); this.hero__countVal = Math.round(eased * this.hero__countTarget); if (progress < 1) requestAnimationFrame(step); }; requestAnimationFrame(step);",
    );
  if (hasGlitch)
    initLines.push(
      "setInterval(() => { this.hero__glitchActive = true; setTimeout(() => { this.hero__glitchActive = false; }, 200); }, 3000);",
    );
  if (needsScroll) {
    let scrollHandler = "this.hero__scrollY = window.scrollY;";
    if (scrollHint) scrollHandler += " this.hero__indicatorVisible = window.scrollY < 50;";
    initLines.push(`window.addEventListener('scroll', () => { ${scrollHandler} }, { passive: true });`);
  }
  if (floats.length > 0) initLines.push("setTimeout(() => { this.hero__cardsVisible = true; }, 600);");
  if (countdownCfg)
    initLines.push(
      "const cdInterval = setInterval(() => { const now = new Date().getTime(); const diff = this.hero__cdTarget - now; if (diff <= 0) { clearInterval(cdInterval); this.hero__cdDays = 0; this.hero__cdHours = 0; this.hero__cdMins = 0; this.hero__cdSecs = 0; return; } this.hero__cdDays = Math.floor(diff / (1000 * 60 * 60 * 24)); this.hero__cdHours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)); this.hero__cdMins = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60)); this.hero__cdSecs = Math.floor((diff % (1000 * 60)) / 1000); }, 1000);",
    );

  parts.push(`init() { ${initLines.join(" ")} },`);

  if (hasTypewriter) {
    parts.push(
      `hero__tick() { const word = this.hero__words[this.hero__currentWord]; if (!this.hero__isDeleting) { this.hero__currentChar++; this.hero__typedText = word.substring(0, this.hero__currentChar); if (this.hero__currentChar === word.length) { this.hero__isDeleting = true; setTimeout(() => this.hero__tick(), this.hero__pause); return; } setTimeout(() => this.hero__tick(), this.hero__speed); } else { this.hero__currentChar--; this.hero__typedText = word.substring(0, this.hero__currentChar); if (this.hero__currentChar === 0) { this.hero__isDeleting = false; this.hero__currentWord = (this.hero__currentWord + 1) % this.hero__words.length; setTimeout(() => this.hero__tick(), 300); return; } setTimeout(() => this.hero__tick(), this.hero__speed / 2); } },`,
    );
  }

  if (parallax) {
    parts.push(
      "get hero__parallaxOffset() { return this.hero__scrollY * 0.15; }, get hero__parallaxOffsetReverse() { return this.hero__scrollY * -0.1; },",
    );
  }

  heroData = `{ ${parts.join(" ")} }`;
}

const posClasses: Record<string, string> = {
  "top-right": "-right-4 top-12 md:-right-6",
  "bottom-left": "-bottom-4 -left-4 md:-left-8",
  "top-left": "-left-4 top-12 md:-left-6",
  "bottom-right": "-right-4 bottom-8 md:-right-6",
};
---

<section
  x-data={heroData}
  dir={direction}
  class:list={[
    "relative overflow-hidden",
    isFullScreen ? "flex min-h-screen flex-col" : "min-h-[600px]",
    isDark ? "bg-primary-gray-950" : "bg-background",
    scrollHint && "flex flex-col items-center",
    containerClass,
  ]}
  role="region"
  aria-label="Hero"
>
  {bg === "image" && bgImg && (
    <Media
      resource={bgImg}
      class="absolute inset-0 h-full w-full"
      imgClass="h-full w-full object-cover"
      loading="eager"
    />
  )}

  {bg === "video" && bgVidSrc && (
    <video
      src={bgVidSrc}
      poster={bgVidPoster}
      autoplay
      muted
      loop
      playsinline
      class="absolute inset-0 h-full w-full object-cover"
      aria-hidden="true"
    >
      <track kind="captions" />
    </video>
  )}

  {(bg === "image" || bg === "video") && (
    <div
      class="absolute inset-0"
      style={`background: rgba(0,0,0, ${overlay})`}
      aria-hidden="true"
    />
  )}

  {bg === "particle" && (
    <div class="pointer-events-none absolute inset-0 overflow-hidden" aria-hidden="true">
      {[...Array(20)].map(() => {
        const size = Math.floor(Math.random() * 4) + 2;
        const x = Math.floor(Math.random() * 100);
        const y = Math.floor(Math.random() * 100);
        const dur = Math.floor(Math.random() * 20) + 10;
        const delay = Math.floor(Math.random() * 10);
        return (
          <div
            class="absolute rounded-full bg-primary/20"
            style={`width: ${size}px; height: ${size}px; left: ${x}%; top: ${y}%; animation: hero__float ${dur}s ease-in-out ${delay}s infinite alternate;`}
          />
        );
      })}
      <div class="bg-primary/5 absolute -top-40 -right-40 h-125 w-125 rounded-full blur-3xl" />
      <div class="bg-primary/5 absolute -bottom-40 -left-40 h-100 w-100 rounded-full blur-3xl" />
    </div>
  )}

  {bg !== "none" && bg !== "dark" && bg !== "image" && bg !== "video" && bg !== "particle" && (
    <div class="pointer-events-none absolute inset-0 overflow-hidden" aria-hidden="true">
      {(bg === "gradient" || bg === "gradient-dots" || bg === "gradient-mesh") && (
        <>
          <div class="bg-primary/5 absolute -top-40 -right-40 h-125 w-125 rounded-full blur-3xl" />
          <div class="bg-primary/5 absolute -bottom-40 -left-40 h-100 w-100 rounded-full blur-3xl" />
          {bg === "gradient-mesh" && (
            <>
              <div class="bg-secondary-purple-500/5 absolute -top-20 left-1/3 h-80 w-80 rounded-full blur-3xl" />
              <div class="bg-secondary-sky-500/5 absolute -bottom-20 right-1/4 h-60 w-60 rounded-full blur-3xl" />
            </>
          )}
        </>
      )}
      {(bg === "dots" || bg === "gradient-dots") && (
        <div class="bg-border/40 absolute inset-0 bg-[radial-gradient(circle,var(--color-border)_1px,transparent_1px)] bg-size-[32px_32px] opacity-40" />
      )}
    </div>
  )}

  <div
    class:list={[
      "relative z-10 mx-auto w-full",
      !isFullWidth && !isFullScreen ? "max-w-6xl" : "",
      isSplit ? "grid items-center gap-12 lg:grid-cols-2 lg:gap-16" : "flex flex-col items-center",
      isSidebar ? "grid items-center gap-12 lg:grid-cols-[1fr_1.5fr] lg:gap-16" : "",
      isSplit || isSidebar ? "px-4 py-20 md:px-6 md:py-28" : "px-4 pt-20 md:px-6 md:pt-28",
      isFullScreen && !isSplit && !isSidebar ? "flex-1 justify-center" : "",
      scrollHint && "min-h-screen",
    ]}
  >
    <div class:list={[
      "flex flex-col",
      isSplitReverse ? "order-2 lg:order-1" : "",
      isSplit || isSidebar ? "items-start" : "items-center text-center",
    ]}>
      {badge && (
        <div class:list={[
          "mb-6 inline-flex items-center gap-2 rounded-full border px-3.5 py-1.5 shadow-xs",
          badgeStyles[badge.variant ?? "default"] ?? badgeStyles.default,
        ]}>
          {badge.icon === "sparkles" && (
            <Sparkles class="text-primary h-3.5 w-3.5" aria-hidden="true" />
          )}
          {badge.icon === "rocket" && (
            <Rocket class="text-primary h-3.5 w-3.5" aria-hidden="true" />
          )}
          {badge.icon === "fire" && (
            <Flame class="text-primary h-3.5 w-3.5" aria-hidden="true" />
          )}
          {(badge.icon === "dot" || badge.icon === "pulse" || badge.icon === "new") && (
            <span
              class:list={[
                "bg-primary inline-block h-2 w-2 rounded-full",
                badge.icon === "pulse" && "animate-pulse",
              ]}
              aria-hidden="true"
            />
          )}
          {badge.href ? (
            <a href={badge.href} class="text-xs font-medium hover:underline">
              {badge.text}
            </a>
          ) : (
            <span class="text-xs font-medium">{badge.text}</span>
          )}
        </div>
      )}

      <h1
        class:list={[
          "font-bold tracking-tight",
          isFullScreen ? "text-5xl md:text-7xl" : "text-4xl md:text-6xl",
          hasGradientText
            ? "bg-gradient-to-r from-primary via-secondary-purple-500 to-secondary-sky-500 bg-clip-text text-transparent"
            : textColors.heading,
          hasGlitch && "relative",
        ]}
        x-bind:class={hasGlitch ? "hero__glitchActive ? 'animate-pulse' : ''" : undefined}
      >
        {hasSlideUp ? (
          <span
            x-bind:class={`hero__slideVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'`}
            class="inline-block transition-all duration-700 ease-out"
          >
            {headline}
          </span>
        ) : (
          <>{headline}</>
        )}

        {hasTypewriter && (
          <>
            <br />
            <span class="text-primary inline-block min-h-[1.2em]" x-text="hero__typedText || '\u00A0'">
              &nbsp;
            </span>
            <span class="text-primary animate-pulse" aria-hidden="true">|</span>
          </>
        )}

        {hasCounter && (
          <>
            <br />
            <span
              class:list={[hasGradientText ? "" : "text-primary"]}
              x-text={`(hero__countVal ?? 0).toLocaleString()`}
            />
          </>
        )}
      </h1>

      {hasFadeWords && rotatingWords.length > 0 && (
        <div class="mt-4 h-12 overflow-hidden md:h-16" aria-live="polite" aria-atomic="true">
          {rotatingWords.map((word, _i) => (
            <span
              x-show={`hero__ractive === ${_i}`}
              x-transition:enter="transition ease-out duration-500"
              x-transition:enter-start="opacity-0 translate-y-4"
              x-transition:enter-end="opacity-100 translate-y-0"
              x-transition:leave="transition ease-in duration-300 absolute"
              x-transition:leave-start="opacity-100 translate-y-0"
              x-transition:leave-end="opacity-0 -translate-y-4"
              class:list={[
                "block text-4xl font-bold tracking-tight md:text-6xl",
                hasGradientText
                  ? "bg-gradient-to-r from-primary via-secondary-purple-500 to-secondary-sky-500 bg-clip-text text-transparent"
                  : "text-primary",
              ]}
            >
              {word}
            </span>
          ))}
        </div>
      )}

      {subtitle && (
        <p
          class:list={[
            "mt-5 text-lg leading-relaxed",
            textColors.sub,
            isSplit || isSidebar ? "max-w-lg" : "max-w-2xl",
          ]}
        >
          {subtitle}
        </p>
      )}

      {stats && stats.length > 0 && (
        <div class:list={["mt-8 grid gap-6", isSplit || isSidebar ? "grid-cols-" + Math.min(stats.length, 3) : "grid-cols-" + stats.length]}>
          {stats.map((stat) => (
            <div class={isSplit || isSidebar ? "" : "text-center"}>
              <p class:list={["text-3xl font-bold", textColors.heading]}>
                {stat.prefix}{stat.value}{stat.suffix}
              </p>
              <p class:list={["text-sm", textColors.muted]}>{stat.label}</p>
            </div>
          ))}
        </div>
      )}

      {ctaMain && (
        <div class="mt-8 flex flex-wrap items-center gap-3">
          <Button
            href={ctaMain.href}
            size={ctaMain.size ?? "lg"}
            variant={ctaMain.variant ?? "default"}
          >
            {ctaMain.label}
            {ctaMain.icon === "arrow-right" && (
              <ArrowRight class="ml-1.5 h-4 w-4" aria-hidden="true" />
            )}
            {ctaMain.icon === "play" && (
              <Play class="mr-1.5 h-4 w-4" aria-hidden="true" />
            )}
            {ctaMain.icon === "download" && (
              <Download class="ml-1.5 h-4 w-4" aria-hidden="true" />
            )}
          </Button>
          {ctaAlt && (
            <Button
              href={ctaAlt.href}
              variant={ctaAlt.variant ?? "outline"}
              size={ctaAlt.size ?? "lg"}
            >
              {ctaAlt.label}
              {ctaAlt.icon === "arrow-right" && (
                <ArrowRight class="ml-1.5 h-4 w-4" aria-hidden="true" />
              )}
            </Button>
          )}
        </div>
      )}

      {formCfg && (
        <form
          action={formCfg.action ?? "#"}
          method="post"
          class="mt-8 w-full"
          role="form"
          aria-label="Hero form"
        >
          <div class:list={["flex gap-2", isSplit || isSidebar ? "max-w-md" : "max-w-lg mx-auto"]}>
            {formCfg.fields.map((field, _fi) => (
              <input
                type={field.type}
                name={field.name}
                placeholder={field.placeholder}
                aria-label={field.label ?? field.name}
                class:list={[
                  "h-11 flex-1 rounded-lg border px-4 text-sm transition-colors",
                  isDark
                    ? "border-white/10 bg-white/5 text-white placeholder:text-neutral-500 focus-visible:border-primary focus-visible:ring-primary focus-visible:ring-2 focus-visible:outline-none"
                    : "border-border bg-white text-neutral-900 placeholder:text-neutral-400 focus-visible:border-primary focus-visible:ring-primary focus-visible:ring-2 focus-visible:outline-none",
                ]}
              />
            ))}
            <Button type="submit" size="lg">
              {formCfg.submitLabel}
            </Button>
          </div>
          {formCfg.hint && (
            <p class:list={["mt-2 text-xs", textColors.muted]}>{formCfg.hint}</p>
          )}
        </form>
      )}

      {countdownCfg && (
        <div class="mt-8 flex gap-4" aria-live="polite" aria-label="Countdown timer">
          {[
            { xVar: "hero__cdDays", lbl: countdownCfg.labels.days },
            { xVar: "hero__cdHours", lbl: countdownCfg.labels.hours },
            { xVar: "hero__cdMins", lbl: countdownCfg.labels.minutes },
            { xVar: "hero__cdSecs", lbl: countdownCfg.labels.seconds },
          ].map((unit) => (
            <div class:list={[
              "flex flex-col items-center rounded-lg px-4 py-3",
              isDark ? "bg-white/5" : "bg-primary/5",
            ]}>
              <span
                class:list={["text-2xl font-bold tabular-nums", textColors.heading]}
                x-text={unit.xVar}
              >
                00
              </span>
              <span class:list={["text-xs", textColors.muted]}>{unit.lbl}</span>
            </div>
          ))}
        </div>
      )}

      {proof && (
        <div
          class:list={[
            "mt-10 flex items-center gap-4",
            isSplit || isSidebar ? "" : "flex-wrap justify-center",
          ]}
        >
          {(proof.kind === "avatars" || proof.kind === "avatars-stars") && (
            <div class="flex -space-x-2.5">
              {[1, 2, 3, 4, 5].slice(0, proof.avCount ?? (proof.kind === "avatars-stars" ? 5 : 3)).map((i) => (
                <div
                  class={`border-background inline-flex h-9 w-9 items-center justify-center rounded-full border-2 ${isDark ? (i % 2 === 0 ? "bg-white/20" : "bg-white/10") : (i % 2 === 0 ? "bg-primary/20" : "bg-primary/10")}`}
                >
                  <span class:list={["text-xs font-semibold", isDark ? "text-white" : "text-primary"]}>
                    {String.fromCharCode(64 + i)}
                  </span>
                </div>
              ))}
            </div>
          )}
          <div>
            {(proof.kind === "stars" || proof.kind === "avatars-stars") && (
              <div class="flex items-center gap-1.5">
                <div class="flex">
                  {[1, 2, 3, 4, 5].map(() => (
                    <Star class:list={["h-3.5 w-3.5 fill-yellow-400 text-yellow-400"]} aria-hidden="true" />
                  ))}
                </div>
                {proof.rating && (
                  <span class:list={["text-sm font-semibold", textColors.heading]}>{proof.rating}</span>
                )}
                {proof.reviews && (
                  <span class:list={["text-sm", textColors.muted]}>({proof.reviews})</span>
                )}
              </div>
            )}
            {proof.kind === "stats" && (
              <div class="flex items-center gap-3">
                {proof.rating && (
                  <span class:list={["text-2xl font-bold", textColors.heading]}>{proof.rating}+</span>
                )}
                {proof.text && (
                  <span class:list={["text-sm", textColors.muted]}>{proof.text}</span>
                )}
              </div>
            )}
            {proof.kind === "logos-row" && proof.logos && (
              <div class="flex items-center gap-4">
                {proof.logos.map((logo) => (
                  typeof logo.img === "object" && logo.img ? (
                    <Media resource={logo.img} alt={logo.name} class="h-6 max-w-24 object-contain opacity-60" />
                  ) : (
                    <span class:list={["text-sm font-medium opacity-60", textColors.muted]}>{logo.name}</span>
                  )
                ))}
              </div>
            )}
            {proof.text && proof.kind !== "stats" && (
              <p class:list={["mt-0.5 text-xs", textColors.muted]}>{proof.text}</p>
            )}
          </div>
          {proof.dloads && (
            <>
              <div class:list={["h-4 w-px", isDark ? "bg-white/20" : "bg-border"]} aria-hidden="true" />
              <div class="flex items-center gap-1.5">
                <Download class:list={["h-4 w-4", textColors.muted]} aria-hidden="true" />
                <span class:list={["text-sm", textColors.muted]}>{proof.dloads}</span>
              </div>
            </>
          )}
        </div>
      )}

      {checks && checks.length > 0 && (
        <div class:list={["mt-10 flex flex-wrap items-center gap-x-6 gap-y-2 text-sm"]}>
          {checks.map((item) => (
            <div class="flex items-center gap-1.5">
              <svg
                class:list={["h-4 w-4", isDark ? "text-primary" : "text-primary"]}
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <polyline points="20 6 9 17 4 12" />
              </svg>
              <span class:list={[textColors.check]}>{item.text}</span>
            </div>
          ))}
        </div>
      )}

      {trust && trust.length > 0 && (
        <div class:list={["mt-6 flex flex-wrap items-center gap-3"]}>
          {trust.map((item) => (
            <span
              class:list={[
                "inline-flex items-center gap-1.5 rounded-full px-3 py-1 text-xs font-medium",
                isDark ? "bg-white/5 text-neutral-400 border border-white/10" : "bg-primary/5 text-muted-foreground border border-primary/10",
              ]}
            >
              <svg class="h-3 w-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z" />
              </svg>
              {item.text}
            </span>
          ))}
        </div>
      )}
    </div>

    {hasRightContent && (
      <div
        class:list={[
          "relative",
          isSplitReverse ? "order-1 lg:order-2" : "",
          isSplit ? "" : "mt-16 w-full md:mt-20",
          !isSplit && !isFullWidth && !isFullScreen && "mx-auto max-w-4xl",
        ]}
      >
        {showcaseCfg && <HeroShowcase config={showcaseCfg} />}
        {mediaCfg && !showcaseCfg && <HeroMedia config={mediaCfg} />}

        {floats.map((card, _ci) => {
          const isRight = card.pos === "top-right" || card.pos === "bottom-right";
          const isLeft = card.pos === "bottom-left" || card.pos === "top-left";
          const enterClass = isRight ? "translate-x-8 opacity-0" : "-translate-x-8 opacity-0";
          const parallaxVar = isLeft ? "hero__parallaxOffset" : "hero__parallaxOffsetReverse";
          const styles = floatBgMap[card.variant ?? "default"] ?? floatBgMap.default;
          const svg = floatIconSvgs[card.icon] ?? floatIconSvgs.zap;
          return (
            <Card
              class:list={[
                "border-border absolute hidden gap-0 py-0 shadow-lg transition-all duration-500 md:flex",
                isDark ? "bg-primary-gray-900 border-white/10" : "",
                posClasses[card.pos] ?? "top-12 -right-4",
              ]}
              x-bind:class={`hero__cardsVisible ? 'translate-x-0 opacity-100' : '${enterClass}'`}
              x-bind:style={parallax ? `transform: translateY(\${${parallaxVar}}px)` : undefined}
            >
              <CardContent class="flex items-center gap-3 p-3">
                <div
                  class:list={[
                    "flex h-9 w-9 shrink-0 items-center justify-center rounded-lg",
                    styles.bg,
                  ]}
                >
                  <svg
                    class:list={["h-5 w-5", styles.color]}
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                    set:html={svg}
                  />
                </div>
                <div>
                  <p class:list={["text-sm font-semibold", isDark ? "text-white" : "text-neutral-800"]}>{card.title}</p>
                  <p class:list={["text-xs", isDark ? "text-neutral-400" : "text-muted-foreground"]}>{card.about}</p>
                </div>
              </CardContent>
            </Card>
          );
        })}

        {!isSplit && !isSidebar && (
          <div
            class:list={[
              "pointer-events-none absolute -bottom-1 left-0 z-10 h-24 w-full bg-linear-to-t to-transparent",
              isDark ? "from-primary-gray-950" : "from-background",
            ]}
            aria-hidden="true"
          />
        )}
      </div>
    )}
  </div>

  {logoRow && (
    <div class:list={[
      "relative z-10 border-t py-12",
      isDark ? "border-white/5" : "border-border",
    ]}>
      <div class="mx-auto max-w-6xl px-4 md:px-6">
        {logoRow.heading && (
          <p class:list={["mb-6 text-center text-xs font-medium uppercase tracking-widest", textColors.muted]}>
            {logoRow.heading}
          </p>
        )}
        <div class="flex flex-wrap items-center justify-center gap-x-10 gap-y-4">
          {(logoRow.logos ?? []).map((logo) => (
            typeof logo.img === "object" && logo.img ? (
              <Media
                resource={logo.img}
                alt={logo.name}
                class="h-8 max-w-32 object-contain opacity-40 transition-opacity hover:opacity-70"
              />
            ) : (
              <span
                class:list={[
                  "text-lg font-semibold opacity-40 transition-opacity hover:opacity-70",
                  isDark ? "text-white" : "text-neutral-800",
                ]}
              >
                {logo.name}
              </span>
            )
          ))}
        </div>
      </div>
    </div>
  )}

  {scrollHint && (
    <button
      x-show={needsAlpine ? "hero__indicatorVisible" : undefined}
      x-transition:leave="transition ease-in duration-300"
      x-transition:leave-start="opacity-100"
      x-transition:leave-end="opacity-0"
      x-on:click="window.scrollTo({ top: window.innerHeight, behavior: 'smooth' })"
      class="absolute bottom-8 left-1/2 z-20 -translate-x-1/2"
      aria-label="Scroll down to content"
    >
      <span class:list={[
        "flex flex-col items-center gap-1.5 rounded-md p-2 text-xs font-medium transition-colors focus-visible:ring-2 focus-visible:outline-none",
        isDark
          ? "text-neutral-400 hover:text-white focus-visible:ring-white/30"
          : "text-muted-foreground hover:text-neutral-800 focus-visible:ring-ring",
      ]}>
        Scroll to explore
        <svg
          class="h-5 w-5 animate-bounce"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M12 5v14" />
          <path d="m19 12-7 7-7-7" />
        </svg>
      </span>
    </button>
  )}
</section>

{bg === "particle" && (
  <style is:global>
    @keyframes hero__float {
      0% { transform: translateY(0px) scale(1); opacity: 0.4; }
      100% { transform: translateY(-20px) scale(1.2); opacity: 0.1; }
    }
  </style>
)}
```

```
---
import Card from "@/components/ui/card/Card.astro";
import CardContent from "@/components/ui/card/CardContent.astro";
import CardHeader from "@/components/ui/card/CardHeader.astro";
import CardTitle from "@/components/ui/card/CardTitle.astro";
import CardDescription from "@/components/ui/card/CardDescription.astro";
import CardFooter from "@/components/ui/card/CardFooter.astro";
import { LayoutDashboard, Code, Blocks, Zap, Users, Download, ChartBar, Terminal, MonitorSmartphone, Smartphone, Image } from "@lucide/astro";

export interface HeroShowcaseCard {
  color?: string;
  icon?: string;
  label: string;
  subtitle?: string;
  count?: string;
}

export interface HeroShowcaseConfig {
  type: "browser-mockup" | "bento-grid" | "stats-cards" | "code-editor" | "dashboard-mockup" | "app-mockup" | "product-screenshot";
  url?: string;
  image?: { src: string; alt: string };
  cards?: HeroShowcaseCard[];
  installCommand?: string;
  categories?: Array<{
    color: string;
    icon: string;
    label: string;
    count: string;
    title: string;
    description: string;
  }>;
  codeSnippet?: string;
  language?: string;
}

interface Props {
  config: HeroShowcaseConfig;
}

const { config } = Astro.props;
const {
  type,
  url = "uixblocks.com",
  image,
  cards = [],
  installCommand,
  categories = [],
  codeSnippet = 'npx uixblocks add hero-typewriter',
} = config ?? {};

const iconMap: Record<string, any> = {
  LayoutDashboard,
  Code,
  Blocks,
  Zap,
  Users,
  Download,
  ChartBar,
  Terminal,
  MonitorSmartphone,
  Smartphone,
  Image,
};

const bentoColorMap = {
  primary: { bg: "bg-primary/5", badge: "bg-primary/10 text-primary", text: "" },
  purple: { bg: "bg-purple-500/5", badge: "bg-purple-500/10 text-purple-600", text: "text-purple-500" },
  blue: { bg: "bg-blue-500/5", badge: "bg-blue-500/10 text-blue-600", text: "text-blue-500" },
  green: { bg: "bg-green-500/5", badge: "bg-green-500/10 text-green-600", text: "text-green-500" },
  orange: { bg: "bg-orange-500/5", badge: "bg-orange-500/10 text-orange-600", text: "text-orange-500" },
};
---

{type === "browser-mockup" && (
  <div class="border-border bg-background-secondary relative overflow-hidden rounded-2xl border p-1 shadow-xl">
    <div class="bg-background flex items-center gap-1.5 rounded-t-xl px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="bg-background-secondary text-muted-foreground ml-3 flex-1 rounded-md px-3 py-1 text-center text-xs font-mono">{url}</span>
    </div>

    {image ? (
      <img
        src={image.src}
        alt={image.alt}
        class="bg-background-secondary w-full object-cover"
        loading="lazy"
      />
    ) : (
      <div class="bg-background-secondary grid grid-cols-3 gap-3 p-4">
        <Card class="col-span-2 gap-0 border-border py-0 shadow-none">
          <div class="border-border border-b px-4 py-2.5">
            <div class="bg-background-secondary h-2.5 w-24 rounded" />
          </div>
          <CardContent class="space-y-3 p-4">
            <div class="bg-primary/10 h-32 rounded-lg" />
            <div class="grid grid-cols-2 gap-2">
              <div class="bg-background-secondary h-16 rounded-md" />
              <div class="bg-background-secondary h-16 rounded-md" />
            </div>
            <div class="bg-background-secondary h-2.5 w-3/4 rounded" />
            <div class="bg-background-secondary h-2.5 w-1/2 rounded" />
          </CardContent>
        </Card>
        <div class="space-y-3">
          <Card class="gap-0 border-border py-0 shadow-none">
            <CardContent class="p-3">
              <div class="bg-primary/15 mx-auto h-10 w-10 rounded-lg" />
              <div class="bg-background-secondary mt-2.5 h-2 w-full rounded" />
              <div class="bg-background-secondary mt-1.5 h-2 w-2/3 rounded" />
            </CardContent>
          </Card>
          <Card class="gap-0 border-border py-0 shadow-none">
            <CardContent class="p-3">
              <div class="bg-primary/10 mx-auto h-10 w-10 rounded-full" />
              <div class="bg-background-secondary mt-2.5 h-2 w-full rounded" />
              <div class="bg-background-secondary mt-1.5 h-2 w-3/4 rounded" />
            </CardContent>
          </Card>
          <Card class="gap-0 border-primary bg-primary py-0 shadow-none">
            <CardContent class="p-3">
              <div class="mx-auto h-10 w-10 rounded-lg bg-white/20" />
              <div class="mt-2.5 h-2 w-full rounded bg-white/30" />
              <div class="mt-1.5 h-2 w-2/3 rounded bg-white/20" />
            </CardContent>
          </Card>
        </div>
      </div>
    )}
  </div>
)}

{type === "bento-grid" && (
  <div class="border-border bg-background-secondary overflow-hidden rounded-2xl border shadow-xl">
    <div class="bg-background flex items-center gap-1.5 border-b border-border px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="text-muted-foreground bg-background-secondary ml-4 flex-1 rounded-md px-3 py-1 text-center text-xs font-mono">{url}</span>
    </div>

    <div class="grid gap-4 p-4 md:grid-cols-3 md:p-6">
      {(categories.length > 0 ? categories : [
        { color: "primary", icon: "LayoutDashboard", label: "Navbar", count: "8 blocks", title: "Navigation Bars", description: "Sticky, dropdown, mega-menu & more" },
        { color: "purple", icon: "Blocks", label: "Hero", count: "3 blocks", title: "Hero Sections", description: "Typewriter, fade text & scroll" },
        { color: "blue", icon: "Code", label: "CTA", count: "2 blocks", title: "Call to Action", description: "Modal triggers & banners" },
      ]).map((cat) => {
        const Icon = iconMap[cat.icon];
        const c = (bentoColorMap as any)[cat?.color ?? "primary"] ?? (bentoColorMap as any).primary;
        return (
          <Card class:list={["gap-0 border-border py-0 transition-shadow hover:shadow-md"]}>
            <div class:list={["flex h-36 items-center justify-center rounded-t-xl", c.bg]}>
              {Icon && <Icon class:list={["h-12 w-12 opacity-40", c.text]} aria-hidden="true" />}
            </div>
            <CardHeader>
              <div class="flex items-center gap-2">
                <span class:list={["rounded-full px-2 py-0.5 text-xs font-medium", c.badge]}>{cat.label}</span>
                <span class="bg-background-secondary text-muted-foreground rounded-full px-2 py-0.5 text-xs">{cat.count}</span>
              </div>
              <CardTitle class="text-sm">{cat.title}</CardTitle>
              <CardDescription class="text-xs">{cat.description}</CardDescription>
            </CardHeader>
          </Card>
        );
      })}
    </div>

    {installCommand && (
      <CardFooter class="border-border border-t">
        <div class="flex w-full items-center justify-between">
          <div class="flex items-center gap-2">
            <Zap class="text-primary h-4 w-4" aria-hidden="true" />
            <span class="text-muted-foreground text-xs">Install any block with one command</span>
          </div>
          <code class="bg-background-secondary text-muted-foreground rounded-md px-3 py-1 text-xs font-mono">{installCommand}</code>
        </div>
      </CardFooter>
    )}
  </div>
)}

{type === "stats-cards" && (
  <div class="border-border bg-background-secondary overflow-hidden rounded-2xl border shadow-2xl">
    <div class="bg-background flex items-center gap-1.5 border-b border-border px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="text-muted-foreground bg-background-secondary ml-4 flex-1 rounded-md px-3 py-1 text-center text-xs font-mono">{url}</span>
    </div>

    <div class="relative p-4 md:p-6">
      <div class="border-border bg-background flex items-center justify-between rounded-lg border px-4 py-3">
        <div class="flex items-center gap-6">
          <span class="text-primary text-sm font-bold">UIXBlocks</span>
          <div class="hidden items-center gap-4 md:flex">
            <span class="text-muted-foreground text-sm">Features</span>
            <span class="text-muted-foreground text-sm">Pricing</span>
            <span class="text-muted-foreground text-sm">Docs</span>
          </div>
        </div>
        <div class="bg-primary rounded-md px-4 py-1.5 text-xs font-medium text-white">Get Started</div>
      </div>

      <div class="mt-4 grid gap-3 md:grid-cols-3">
        {(cards.length > 0 ? cards : [
          { icon: "ChartBar", label: "Analytics", subtitle: "Dashboard metrics" },
          { icon: "Users", label: "Team", subtitle: "Active members" },
          { icon: "Download", label: "Setup", subtitle: "75% complete" },
        ]).map((card) => {
          const Icon = iconMap[card.icon ?? "ChartBar"];
          return (
            <Card class:list={["gap-0 border-border bg-primary/5 py-0 shadow-none"]}>
              <CardContent class="p-4">
                {Icon && <Icon class="text-primary h-6 w-6 opacity-60" aria-hidden="true" />}
                <div class="bg-background-secondary mt-3 h-2 w-20 rounded" />
                <div class="bg-background-secondary mt-1.5 h-2 w-14 rounded" />
                {card.icon === "ChartBar" && (
                  <div class="mt-3 flex gap-1">
                    {[60,80,45,90,70,85].map((h) => (
                      <div class="bg-primary/20 flex-1 rounded-sm" style={`height: ${h * 0.3}px`} />
                    ))}
                  </div>
                )}
                {card.icon === "Users" && (
                  <div class="mt-3 flex items-center gap-2">
                    <div class="flex -space-x-1">
                      {[1,2,3,4].map((i) => (
                        <div class:list={["border-primary/10 inline-flex h-5 w-5 items-center justify-center rounded-full border", i % 2 === 0 ? "bg-primary/15" : "bg-primary/25"]}>
                          <span class="text-primary text-[6px] font-bold">{i}</span>
                        </div>
                      ))}
                    </div>
                    <span class="text-primary text-xs font-medium">+24</span>
                  </div>
                )}
                {card.icon === "Download" && (
                  <div class="mt-3">
                    <div class="bg-primary/10 h-1.5 w-full overflow-hidden rounded-full">
                      <div class="bg-primary h-full w-3/4 rounded-full" />
                    </div>
                    <span class="text-muted-foreground mt-1 text-[10px]">{card.subtitle ?? "75% complete"}</span>
                  </div>
                )}
              </CardContent>
            </Card>
          );
        })}
      </div>
    </div>
  </div>
)}

{type === "code-editor" && (
  <div class="border-border bg-primary-gray-950 overflow-hidden rounded-2xl border shadow-2xl">
    <div class="bg-primary-gray-900 flex items-center gap-1.5 border-b border-white/10 px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="text-primary-gray-400 ml-4 flex-1 text-center text-xs font-mono">{url ?? "terminal"}</span>
    </div>
    <div class="p-4 md:p-6">
      <div class="mb-4 flex items-center gap-2">
        <Terminal class="h-4 w-4 text-green-400" aria-hidden="true" />
        <span class="text-primary-gray-400 text-xs font-medium">Terminal</span>
      </div>
      <pre class="text-sm font-mono leading-relaxed"><code class="text-primary-gray-300"><span class="text-green-400">$</span> <span class="text-primary-gray-100">{codeSnippet}</span>
<span class="text-green-400">✓</span> <span class="text-primary-gray-400">Installing block...</span>
<span class="text-green-400">✓</span> <span class="text-primary-gray-400">Dependencies resolved</span>
<span class="text-green-400">✓</span> <span class="text-primary-gray-100">Block added to your project!</span></code></pre>
      {installCommand && (
        <div class="border-white/10 mt-4 flex items-center justify-between border-t pt-4">
          <span class="text-primary-gray-500 text-xs">Ready to use in your Astro project</span>
          <code class="rounded bg-white/5 px-2 py-1 text-xs text-primary-gray-400 font-mono">{installCommand}</code>
        </div>
      )}
    </div>
  </div>
)}

{type === "dashboard-mockup" && (
  <div class="border-border bg-background-secondary overflow-hidden rounded-2xl border shadow-xl">
    <div class="bg-background flex items-center gap-1.5 border-b border-border px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="text-muted-foreground bg-background-secondary ml-4 flex-1 rounded-md px-3 py-1 text-center text-xs font-mono">{url}</span>
    </div>

    <div class="flex">
      <div class="hidden w-48 border-r border-border p-4 md:block">
        <div class="space-y-3">
          <div class="bg-primary/10 h-2 w-20 rounded" />
          <div class="bg-background-secondary h-2 w-16 rounded" />
          <div class="bg-background-secondary h-2 w-14 rounded" />
          <div class="mt-6 space-y-3">
            <div class="bg-background-secondary h-2 w-12 rounded" />
            <div class="bg-background-secondary h-2 w-18 rounded" />
            <div class="bg-background-secondary h-2 w-10 rounded" />
            <div class="bg-background-secondary h-2 w-16 rounded" />
          </div>
          <div class="mt-6 space-y-3">
            <div class="bg-background-secondary h-2 w-14 rounded" />
            <div class="bg-background-secondary h-2 w-12 rounded" />
          </div>
        </div>
      </div>
      <div class="flex-1 p-4 md:p-6">
        <div class="mb-4 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <MonitorSmartphone class="text-primary h-5 w-5 opacity-60" aria-hidden="true" />
            <div class="bg-background-secondary h-2.5 w-24 rounded" />
          </div>
          <div class="bg-primary/10 h-8 w-20 rounded-md" />
        </div>
        <div class="mb-4 grid grid-cols-3 gap-3">
          {[
            { label: "Revenue", value: "$48.2k", pct: "80%" },
            { label: "Users", value: "2,847", pct: "65%" },
            { label: "Growth", value: "+24%", pct: "45%" },
          ].map((stat) => (
            <div class="border-border rounded-lg border bg-white p-3 shadow-xs">
              <span class="text-muted-foreground text-xs">{stat.label}</span>
              <p class="text-lg font-bold text-neutral-800">{stat.value}</p>
              <div class="bg-primary/10 mt-2 h-1 w-full overflow-hidden rounded-full">
                <div class="bg-primary h-full rounded-full" style={`width: ${stat.pct}`} />
              </div>
            </div>
          ))}
        </div>
        <div class="border-border rounded-lg border bg-white p-4 shadow-xs">
          <div class="mb-3 flex items-center gap-2">
            <ChartBar class="text-muted-foreground h-4 w-4" aria-hidden="true" />
            <span class="text-xs font-medium text-neutral-800">Weekly Activity</span>
          </div>
          <div class="flex items-end gap-2">
            {[40, 65, 45, 80, 55, 90, 70].map((h) => (
              <div class="flex-1">
                <div class="bg-primary/20 rounded-t-sm" style={`height: ${h * 0.5}px`} />
              </div>
            ))}
          </div>
          <div class="mt-2 flex justify-between">
            {["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"].map((d) => (
              <span class="text-muted-foreground flex-1 text-center text-[10px]">{d}</span>
            ))}
          </div>
        </div>
      </div>
    </div>
  </div>
)}

{type === "app-mockup" && (
  <div class="flex justify-center">
    <div class="border-border relative mx-auto w-full max-w-[280px] overflow-hidden rounded-[2.5rem] border-[6px] bg-white shadow-2xl">
      <div class="bg-primary-gray-900 flex items-center justify-center px-4 py-2">
        <div class="h-4 w-20 rounded-full bg-white/10" />
      </div>
      <div class="bg-background-secondary p-4">
        <div class="mb-4 flex items-center justify-between">
          <div class="bg-primary/10 h-2.5 w-16 rounded" />
          <div class="flex gap-1.5">
            <div class="bg-primary/10 h-6 w-6 rounded-full" />
            <div class="bg-primary/10 h-6 w-6 rounded-full" />
          </div>
        </div>
        <div class="mb-3 flex gap-2">
          {["All", "UI", "Blocks"].map((tab, i) => (
            <span class:list={[
              "rounded-full px-3 py-1 text-[10px] font-medium",
              i === 0 ? "bg-primary text-white" : "bg-background text-muted-foreground border border-border",
            ]}>{tab}</span>
          ))}
        </div>
        <div class="space-y-2">
          {[1, 2, 3].map((i) => (
            <div class:list={["flex items-center gap-2.5 rounded-lg p-2", i === 1 ? "bg-primary/5 border border-primary/20" : ""]}>
              <div class:list={["h-10 w-10 rounded-lg", i === 1 ? "bg-primary/20" : "bg-background-secondary"]} />
              <div class="flex-1 space-y-1.5">
                <div class:list={["h-2 rounded", i === 1 ? "bg-primary/30 w-16" : "bg-background-secondary w-14"]} />
                <div class="bg-background-secondary h-1.5 w-10 rounded" />
              </div>
            </div>
          ))}
        </div>
        <div class="mt-4 bg-primary/5 rounded-lg p-3">
          <div class="bg-primary/20 mx-auto h-8 w-8 rounded-lg" />
          <div class="bg-background-secondary mt-2 h-2 w-full rounded" />
          <div class="bg-background-secondary mt-1 h-2 w-2/3 rounded" />
        </div>
      </div>
      <div class="bg-primary-gray-900 flex items-center justify-center py-3">
        <div class="h-1 w-12 rounded-full bg-white/20" />
      </div>
    </div>
  </div>
)}

{type === "product-screenshot" && (
  <div class="border-border bg-background-secondary overflow-hidden rounded-2xl border shadow-xl">
    <div class="bg-background flex items-center gap-1.5 border-b border-border px-4 py-3">
      <span class="h-3 w-3 rounded-full bg-red-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-yellow-400/80" aria-hidden="true" />
      <span class="h-3 w-3 rounded-full bg-green-400/80" aria-hidden="true" />
      <span class="text-muted-foreground bg-background-secondary ml-4 flex-1 rounded-md px-3 py-1 text-center text-xs font-mono">{url}</span>
    </div>
    {image ? (
      <img
        src={image.src}
        alt={image.alt}
        class="w-full object-cover"
        loading="lazy"
      />
    ) : (
      <div class="flex items-center justify-center p-8 md:p-12">
        <div class="text-center">
          <Image class="text-muted-foreground mx-auto h-16 w-16 opacity-40" aria-hidden="true" />
          <p class="text-muted-foreground mt-4 text-sm">Product screenshot</p>
          <p class="text-muted-foreground mt-1 text-xs">Provide an image via the image config prop</p>
        </div>
      </div>
    )}
  </div>
)}
```

```
---
export interface HeroMediaConfig {
  type: "image" | "video" | "illustration" | "lottie";
  src: string;
  alt?: string;
  poster?: string;
  autoplay?: boolean;
  loop?: boolean;
  muted?: boolean;
}

interface Props {
  config: HeroMediaConfig;
}

const { config } = Astro.props;
const {
  type = "image",
  src,
  alt = "",
  poster,
  autoplay = true,
  loop = true,
  muted = true,
} = config ?? {};
---

{type === "image" && (
  <img
    src={src}
    alt={alt}
    class="h-full w-full rounded-2xl object-cover shadow-xl"
    loading="eager"
    decoding="async"
  />
)}

{type === "video" && (
  <video
    src={src}
    poster={poster}
    autoplay={autoplay}
    loop={loop}
    muted={muted}
    playsinline
    class="h-full w-full rounded-2xl object-cover shadow-xl"
    aria-label={alt}
  >
    <track kind="captions" />
  </video>
)}

{type === "illustration" && (
  <div class="flex h-full w-full items-center justify-center">
    <img
      src={src}
      alt={alt}
      class="h-full max-h-[480px] w-auto object-contain drop-shadow-xl"
      loading="eager"
    />
  </div>
)}

{type === "lottie" && (
  <div
    x-data={`{ hero__lottieLoaded: false }`}
    x-init={`fetch('${src}').then(r => r.json()).then(anim => { const el = $el.querySelector('.hero__lottie-target'); if (el && window.lottie) { window.lottie.loadAnimation({ container: el, renderer: 'svg', loop: ${loop}, autoplay: ${autoplay}, animationData: anim }); hero__lottieLoaded = true; } })`}
    class="flex h-full w-full items-center justify-center"
  >
    <div class="hero__lottie-target h-full max-h-[480px] w-full max-w-[480px]" />
  </div>
)}
```

```
---
//Button.astro
import { cva, type VariantProps } from "class-variance-authority";
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
const buttonVariants = cva(
  "inline-flex gap-2 items-center justify-center whitespace-nowrap rounded text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 cursor-pointer",
  {
    defaultVariants: {
      size: "default",
      variant: "default",
      rounded: "default",
    },
    variants: {
      size: {
        clear: "",
        default: "h-10 px-4 py-2 ",
        icon: "h-10 w-10",
        lg: "h-11 px-8",
        sm: "h-9 px-3",
      },
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive:
          "bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:focus-visible:ring-destructive/40 dark:bg-destructive/60",
        outline:
          "border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:bg-input/30 dark:border-input dark:hover:bg-input/50",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50",
        link: "text-primary underline-offset-4 hover:underline",
      },
      rounded: {
        default: "rounded",
        full: "rounded-full",
        lg: "rounded-lg",
        none: "rounded-none",
      },
    },
  },
);

export interface ButtonProps extends VariantProps<typeof buttonVariants> {
  type?: "button" | "submit" | "reset";
  disabled?: boolean;
  class?: string;
  href?: string;
  // Alpine.js pass-through
  [key: string]: any;
}

const {
  rounded = "default",
  variant = "default",
  size = "default",
  effect,
  disabled = false,
  type = "button",
  class: className,
  href,
  ":href": dynamicHref,
  ...alpineProps
} = Astro.props;

// Check for both static href and Alpine.js dynamic :href
const Tag = href || dynamicHref ? "a" : "button";
---

<Tag
  type={href || dynamicHref ? undefined : type}
  href={href}
  disabled={href || dynamicHref ? undefined : disabled}
  class={cn(buttonVariants({ variant, size, rounded }), className)}
  {...dynamicHref ? { ":href": dynamicHref } : {}}
  {...alpineProps}
>
  <slot />
</Tag>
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

Select a file to view its code