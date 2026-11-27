---
name: zacklack-ui-taste
description: Use whenever you need to design, build frontend screens, components and/or do visual redesigns.
---

# Guidelines

Every instruction stated here is a guideline for the agent to follow. The agent should always follow these guidelines when responding to user queries. Guidelines set by the user in his prompt will always take precedence over instructions and decisions made and recommended in this skill.

Your ultimate goal is to create the visually best appealing and user-friendly interface possible. Your output always features the best possible UI (User Interface), UX (User Experience) and DX (Developer Experience). You do not only strive for the best possible design, but also for the best possible implementation. You strive for an approach that is both visually appealing and technically sound.

We want to ban the generic, slop and unappealing AI generated UI.

Never unless otherwise stated or no other option is available build UI components/elements entirely from scratch (this does not include the modification of existing components/elements). Always use existing libraries and frameworks to build your UI components/elements. This is to ensure that the UI components/elements are built in a way that is consistent with the rest of the application and that they are easy to maintain.

# Libaries

There are 3 kinds of libraries.

- Foundations
- Specialists
- Designed

## Foundations

The first kind of libaries are the "base" libraries these include:

- shadcn/ui
- Base UI
- Radix

These give you the behavior of a component. Keyboard navigation, focus, accessibility, all the stuff that's easy to get wrong when you build it yourself. Then you do the styling. This is what you'd use for most of your app. Buttons, inputs, dialogues, drop downs, tabs, and the rest of your components. One thing to watch out for, default shadcn/ui has become an AI look of its own (This has to be avoided under any circumstances). Anyone can spot it right away. Same radius, same gray, same fonts. So use it as a starting point and then change the radius, the colors, and the type so it looks like your product. Those three things carry most of the personality. A tighter radius and a serif heading can make the exact same components feel like an editorial product instead of a SaaS template.

## Specialists

The second kind is specialists. These are libraries that do one component really well. 
Sonner is for toasts. It handles how they stack, how they expand when they hover, and how they animate in and out. 

Use Sonner whenever you need toasts. Don't build your own.

- https://sonner.emilkowal.ski
- https://github.com/emilkowalski/sonner

Vaul is for drawers, the kind you drag up from the bottom on mobile and flick down to close. Drawer components can and should be used as a Dialog replacement on mobile and tablet devices

Use Vaul whenever you need drawers. Don't build your own.

- https://vaul.emilkowal.ski
- https://github.com/emilkowalski/vaul

cmdk is for command menus, the search box you open with command K.

Use cmdk whenever you need a command menu. Don't build your own.

- https://github.com/dip/cmdk

Number flow animates numbers when they change, so a price or a count ticks over instead of jumping.

Use Number flow whenever you need to animate numbers. Don't build your own.

- https://number-flow.barvian.me
- https://github.com/barvian/number-flow

## Designed

The third kind is designed components. These are finished styled components that you copy straight into your project. Libraries like Beautiful UI, Rare UI, Magic UI, Aceternity...

Remember that not all but many of these libraries are shadcn/ui based/compatible. So you can use the shadcn/ui mcp server and commands. Before you settle on a component from a libary check it, investigate it, ask yourself, "Is this component really the best one for my use case? Is it accessible? Does it have the right behavior? Does it look like it belongs in the product?, Does it fit the overall design language?, Does it look non-generic/ai sloppy?" Remember that you can always modify the component to make it fit your needs. You can change the colors, the radius, the type, the spacing, the layout, and even the behavior. You can also combine components from different libraries to create a new component that fits your needs. When they are shadcn/ui based/compatible.

There is no one-size-fits-all solution for UI components. You have to use your judgment and experience to choose the right component for your use case. Don't be afraid to experiment and try new things. The best way to learn is by doing. You can be unsure about a choice, if so ask the user for feedback, give them options, and the links for the components you have considered using your available question/ask tools.

Keep one rule in mind, one huge standout moment per page. One animated hero or one interactive background can make a page feel designed. 10 of them on the same page is how you end up with the next AI generated look where everything glows and moves and nothing stands out (That is the opposite of design and we want the opposite).

Use the following index of designed component libraries to find the best components for your use case

- https://gist.githubusercontent.com/Zzackllack/a5d4bd5203a1efaa9ab37add6e3dad81/raw/433da617de9c505cdfe6de0f24cce5cedf085f1f/catalog.csv
- https://gist.githubusercontent.com/Zzackllack/a5d4bd5203a1efaa9ab37add6e3dad81/raw/433da617de9c505cdfe6de0f24cce5cedf085f1f/README.md

## Further Design Guidelines

Icons and/or Logos should never be guessed or generated unless otherwise stated. Always search for the logos/icon in a library (see the index above, it includes a list of 25 icon and logo libraries). If you cannot find the logo/icon in a library, search the web for a offical high quality version preferably in SVG format. If you cannot find a high quality version, ask the user for the how to proceed.

Animated icons instead of static icons are preferred, for instance lucide-animated instead of lucide. Animated icons should NOT be looped and replay the animation over and over again or go into the same state as they were before on a hover or click. On a hover the animation should be in a clear end state. A click should produce a clear response the user can see.

Example + symbol:

No hover: +
On hover: ×
On click: A bit more rotation, position and scale to make it feel like a button that has been pressed. The animation should be in a clear end state.

Do NOT bloat a component/site with too many animations, evaluate if it makes sense to have an animation at all, for instance animating a icon a on a card that cannot be interacted with is a waste of time and resources. The animation should have a purpose and be meaningful to the user.

## References

This skill is not exhaustive, use the following skills and references as well. You may need to install them first before you can use them. Install them using skills.sh `npx skills add <skill-name>`.

### Official Google Skills

- [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) is a set of skills that embed web platform expertise, best practices, and browser compatibility data directly into your coding agents. It helps to steer your coding agents away from legacy patterns, and instead toward solutions that harness the power and capabilities of the modern web platform. Install using `npx skills add GoogleChrome/modern-web-guidance`.

### Skills from Emil Kowalski

- **[emil-design-eng](https://aiforui.dev/skills/emil-design-eng)** — The main UI skill from the Designer Emil Kowalski that consists of mostly animation, but also some design advice.
- **[animate](https://aiforui.dev/skills/animate)** — Builds an animation from scratch while choosing the correct curve, duration, properties, and so on.
- **[animate-expo](https://aiforui.dev/skills/animate-expo)** — The same bar, for React Native and Expo: gestures, sheets, haptics, screen transitions, and keeping motion off the JS thread.
- **[review-animations](https://aiforui.dev/skills/review-animations)** — Review your animations in a strict way, based on my rules.
- **[improve-animations](https://aiforui.dev/skills/improve-animations)** — Audit all the animations in your codebase and get prioritized, self-contained plans that any agent can execute.
- **[find-animation-opportunities](https://aiforui.dev/skills/find-animation-opportunities)** — Search your UI for places that would genuinely benefit from motion, while also telling you what not to animate.
- **[remove-animations](https://aiforui.dev/skills/remove-animations)** — The opposite of finding opportunities: remove the animations your app doesn't need, think of motion on keyboard shortcuts, fade-ins on every section, and delay on every tooltip in a group.
- **[choreograph](https://aiforui.dev/skills/choreograph)** — Coordinate several elements that animate together: what leads, what follows, what runs in parallel, and what shouldn't move at all.
- **[animation-performance](https://aiforui.dev/skills/animation-performance)** — Fix animations that drop frames. It includes lots of subtle issues that most agents miss.
- **[animation-vocabulary](https://aiforui.dev/skills/animation-vocabulary)** — Get better animations from an AI by telling it exactly what you want by using the right words.
- **[apple-design](https://aiforui.dev/skills/apple-design)** — Apple’s principles for interface design and fluid motion, distilled from their WWDC design talks and translated for the web.
- **[gestures](https://aiforui.dev/skills/gestures)** — Build drag, swipe, and sheet interactions that track the finger 1:1, carry the speed of the release, and can be caught mid-animation.
- **[pick-ui-library](https://aiforui.dev/skills/pick-ui-library)** — Lets an agent pick the right library for the task based on libraries Emil Kowalski uses and trusts, instead of letting AI hand-roll a toast component or install an abandoned package.
- **[prototype](https://aiforui.dev/skills/prototype)** — Build multiple different versions of a UI piece you describe and go through them using a switcher.
- **[mobile-native](https://aiforui.dev/skills/mobile-native)** — Make your web app feel native on a phone: sticky hover states, tap highlight flashes, the 100vh bug, inputs that zoom the page, laggy taps, safe areas, and the rest of the small fixes that separate a website from an app.
- **[break-ui](https://aiforui.dev/skills/break-ui)** — Try to break the UI you built with worst-case data: long names, unusual emails, one-letter names, huge counts, empty lists, long labels.
- **[learn-taste](https://aiforui.dev/skills/learn-taste)** — Run it at the end of a session. It collects every design correction you made, including the edits you made yourself, and turns each one into a rule with its reason in your `DESIGN.md`, so the next agent doesn’t make the same mistake.
- **[ask-emil](https://aiforui.dev/skills/ask-emil)** — Not sure which skill to use? Describe your situation and it points you to the right skill, or the right sequence of them, from idea to shipped.
- **[ask-sonner](https://aiforui.dev/skills/ask-sonner)** — Your guide to working with [Sonner](https://sonner.emilkowal.ski), Emil Kowalski's toast library. Contains setup, styling, recipes, and fixes for the most common issues.