---
title: 'Dropping the Dead Weight: Migrating from Nuxt to Astro'
date: 2026-03-21
description: 'Why I moved my personal site from Nuxt 4 to Astro, how Vue survived the transition as islands, and what I gained by ditching the framework tax.'
tags: ['astro', 'vue', 'performance', 'developer-tooling']
coverImage: 'https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80'
---

# Dropping the Dead Weight: Migrating from Nuxt to Astro

This site was built with Nuxt 4, Vue 3 and Nuxt Content. It's a blog and a personal page, served as static HTML from Cloudflare Pages.

And yet every page was shipping a WASM SQLite database to the browser.

## Nuxt was built for a bigger job

Nuxt is a brilliant framework for full-stack Vue applications. I'd reach for it without hesitation for anything with real interactivity.

My personal site isn't that. It's a blog with two posts and a tag page.

[Nuxt Content](https://content.nuxt.com/) v3 compiles a SQLite database to WebAssembly to power client-side querying. That's useful for apps that filter or search content on the client.

For me it was overhead. The content is baked into the page at build time and nothing queries it on the client, but the runtime can't know that in advance, so it ships the database anyway.

I'd also been fighting view transitions. Nuxt builds them on Vue's `<Transition>` component, which applies styles to elements during the animation. That blocked scroll restoration until the transition finished. Navigate to a post, scroll halfway down, hit back, and you'd sit at the top while the leave animation played out.

I tried tweaking durations, swapping transition modes and overriding scroll behaviour by hand. None of it felt right. At some point you realise you're working around the framework more than with it.

## Astro ships HTML and opts in to JavaScript

[Astro](https://astro.build/) does the one thing I need: generate static HTML from Markdown and ship as little JavaScript as possible. If a component needs interactivity, you opt in with a `client:` directive. Otherwise nothing ships.

[Content collections](https://docs.astro.build/en/guides/content-collections/) replaced Nuxt Content's WASM querying with Zod schemas that only run at build time. Both frameworks validate frontmatter with Zod, so the schema carried over almost unchanged, and there's no database in the browser now.

`<ClientRouter />` handles view transitions. It's a single import with no configuration, and back navigation restores the scroll position.

The Tailwind CSS and Radix Colours setup carried over without an edit. Vue survived too, but only where it's needed. A handful of components need client-side JavaScript. Everything else became `.astro` components, rendered to HTML at build time.

Dark mode shows how less framework means less to maintain. `@nuxtjs/color-mode` handles SSR-safe state, cookie persistence and system preference detection, which is a lot of machinery for a toggle. Now it's a three-line inline script in the `<head>` that reads `localStorage` before the page paints, plus a Vue island for the button. There's no flash and no hydration mismatch.

## Most pages now ship no JavaScript

Pages without islands ship zero JavaScript. Pages with islands only hydrate what they need, and most defer until they scroll into view. The router, the WASM database and the colour mode module that Nuxt brought along for a full application are gone.

This wasn't some heroic refactor. It's a personal blog that, at the time of writing, has two posts. The blog is new, not neglected, and Nuxt would have kept working fine.

But there's something satisfying about a tool built for exactly your use case. You write your content, you build your pages and Astro outputs HTML. When you need interactivity, Vue is right there. When you don't, it stays out of the bundle.
