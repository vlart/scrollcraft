# Scrollcraft

Check the DEMO: https://vlart.github.io/scrollcraft/

**Scroll is the new timeline.** Scrollcraft is a single-page visual experiment built with HTML5 and modern CSS. Native CSS Scroll-driven Animations tie movement to page and element scroll positions. There is no JavaScript, framework, dependency, or build step.

The source is deliberately small: [`index.html`](index.html) contains the content and inline SVG illustration; [`styles.css`](styles.css) contains the design and all motion. The page uses relative paths and works at a GitHub Pages repository subpath.

## Features

| Section | What it demonstrates | Where to look in CSS |
| --- | --- | --- |
| Hero | Geometric editorial design and scroll-linked sticker and star | `Hero`, `hero-drift`, `spark-turn` |
| Reading progress | Fixed progress line tied to the root scroll timeline | `Reading progress`, `progress-fill` |
| Scroll reveal | Fade, slide, scale, and rotation tied to individual view timelines; a growing disc and rotating asterisk | `Scroll reveal`, `reveal-*` |
| Scroll trigger | A timed burst starts while its frame is visibly entering, loops while visible, and reverses before it leaves; scroll-driven or static fallback | `Scroll-triggered animation`, `trigger-*` |
| Parallax | Foreground and background moving at different rates | `Parallax`, `depth-*` |
| Stacking cards | Four editorial cards layered with `position: sticky` | `Stacking cards` |
| Illustration reveal | Original inline SVG uncovered with an animated circular `clip-path` | `Illustration reveal`, `art-unmask` |
| Horizontal story | Four panels driven sideways by the vertical scroll range | `Horizontal storytelling`, `story-travel` |
| Finale | Scroll-linked halo and final message | `Final section`, `final-bloom` |

## Technologies

- HTML5
- Modern CSS, including Grid, Flexbox, custom properties, transforms, `clip-path`, and sticky positioning
- CSS Scroll-driven Animations: `animation-timeline: scroll()`, `animation-timeline: view()`, named view timelines, and `animation-range`
- CSS animation triggers: `timeline-trigger` and `animation-trigger`, where supported


## Browser support and accessibility

Scroll-driven animations need a browser that supports CSS animation timelines. The separate scroll-triggered demo uses newer, experimental `timeline-trigger` and `animation-trigger` features with limited browser support. Chrome and Edge use the timed trigger and pause its continuous motion outside the viewport; browsers with view timelines but without animation triggers use a scroll-driven fallback. Older browsers show the artwork without motion. Unsupported browsers see the complete page and its artwork without hidden content. The desktop horizontal story becomes four readable sections when scroll timelines are unavailable. On narrow screens, the story uses natural vertical scrolling. `prefers-reduced-motion: reduce` disables motion and presents every chapter in document order.

The page uses semantic sections and headings, a skip link, visible focus styles, descriptive text for the illustration, and hidden decorative graphics. Scroll and animation are never needed to reveal essential copy.

## Learn more

- [Scroll-driven Animations](https://scroll-driven-animations.style/)
- [Chrome Developers: Scroll-driven Animations](https://developer.chrome.com/docs/css-ui/scroll-driven-animations)
- [MDN: `animation-timeline`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline)
- [MDN: Using CSS scroll-triggered animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
