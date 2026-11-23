

<p align="center">
  <a href="https://github.com/davidjerleke/embla-carousel" target="_blank"><img width="70" height="70" src="/assets/embla-logo.svg" alt="Embla Carousel"></a>
</p>
<h2 align="center">Accessibility for Embla Carousel</h2>

<p align="center">
  This plugin adds ARIA-spec compliance to the amazing
  <a href="https://github.com/davidjerleke/embla-carousel">Embla Carousel</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/embla-carousel-aria" target="_blank">
    <img src="https://img.shields.io/npm/v/embla-carousel-aria.svg"
  /></a>
  
  <img alt="NPM" src="https://img.shields.io/npm/l/embla-carousel-aria">
  
  <a href="https://bundlephobia.com/result?p=embla-carousel-aria@latest" target="_blank">
    <img
      src="https://img.shields.io/bundlephobia/minzip/embla-carousel-aria?color=%234c1&label=gzip%20size"
    />
  </a>
</p>

> **⚠️ Archived: This plugin will be removed on January 1, 2027.**
>
> Please migrate to the official [Embla Carousel Accessibility plugin](https://www.embla-carousel.com/plugins/accessibility) (`embla-carousel-accessibility`). This package no longer receives updates or fixes.

## Installation

First you need to follow the [installation instructions for Embla Carousel](https://github.com/davidcetinkaya/embla-carousel#installation), after that you can add aria support:

```sh
npm install --save embla-carousel-aria  # yarn add embla-carousel-aria
```

### JavaScript / TypeScript

```js
import EmblaCarousel from 'embla-carousel';
import AriaPlugin from 'embla-carousel-aria';

// initialize Embla Carousel
const embla = EmblaCarousel(
  emblaNode,
  {
    inViewThreshold: 0.25, // Note: Your slide must be in view for it to be tabbable! A high view threshold is recommended.
  },
  [AriaPlugin()]
);
```

### React

```js
import { useEmblaCarousel } from 'embla-carousel-react';
import AriaPlugin from 'embla-carousel-aria';

const EmblaCarouselComponent = ({ children }) => {
  const [emblaRef, embla] = useEmblaCarousel(
    {
      inViewThreshold: 0.25, // Note: Your slide must be in view for it to be tabbable! A high view threshold is recommended.
    },
    [AriaPlugin()]
  );

  // ...
};
```

## Options

### locale

**Type**: string<br/>
**Default**: en-US

Locale to be used in IETF's BCP 47 format.

### live

**Type**: false | "off" | "polite" | "assertive"<br/>
**Default**: false

Whether the screen reader should announce slide changes. Recommended to be turned off if autoscroll is used.

### debounce

**Type**: number<br/>
**Default**: 300

The debounce to use when updating aria properties.

### onFocusChange

**Type**: Function<br/>
**Default**: (evt: HTMLElement, target: HTMLElement) => void

A callback function that is invoked when the focus is moved by the Aria plugin.

## Global Options

You can also set global options that will be applied to all instances. This allows for overriding the default plugin options with your own:

```js
AriaPlugin.globalOptions = {
  debounce: 1000,
};
```

## OS & Browser Support

- Mac OS (Chrome, Firefox, Safari, Edge), Magic Mouse, Magic Trackpad
- Windows (Chrome, Firefox, Edge), Microsoft Precision Touchpads

## Thanks

Kudos to [David Jerleke](https://github.com/davidjerleke) for creating [Embla Carousel](https://github.com/davidjerleke/embla-carousel) with its open API 🙏

## License

MIT.
