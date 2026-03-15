---
title: 'Using Static Analysis to Clean Up Vue Composables'
date: 2026-03-15
description: 'How we used a Knip preprocessor to find unused return properties in Vue composables and gain confidence in cleaning them up.'
tags: ['developer-tooling', 'vue', 'performance', 'dead-code']
coverImage: 'https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=1200&q=80'
---

# Using Static Analysis to Clean Up Vue Composables

Composables in a large Vue codebase pick up return properties over the years. Some stop being used, but nobody deletes them, because you can't be sure what still depends on them. The person who wrote the code has often moved on and taken the context with them.

You don't go digging through logic you didn't write without a good reason. That was true before AI tooling, and it's more true now that agents write code faster than anyone can audit it.

## Knip stops at the module boundary

When you call a composable, it runs all of its setup code: every ref, every watcher, every API call. It doesn't matter which properties the consumer uses. Destructuring the return value lets you grab only what you need, but the composable has no idea what you picked, so it does everything anyway.

We've used [Knip](https://knip.dev/) at work for a while. It finds unused files, dependencies and exports, and it's been brilliant for keeping things tidy as the project grows.

Knip works at module boundaries, though. It tracks what files import and export, not what they use internally, so it can't see unused code inside a composable:

```ts
// useTodos.ts
export function useTodos() {
  const items = ref([]);
  const isLoading = ref(false);

  // This watcher runs regardless of whether anyone
  // destructures `overdue`
  const overdue = ref([]);
  watch(items, (val) => {
    overdue.value = val.filter((t) => isPastDue(t));
  });

  // This fires every time the composable is used,
  // even if no consumer ever reads `stats`
  const stats = ref({});
  watchEffect(async () => {
    stats.value = await fetchTodoStats();
  });

  return {
    items,
    isLoading,
    overdue, // unused, but the watcher still runs
    stats, // unused, but the API call still fires
  };
}

// TodoList.vue
// Knip sees this import and considers useTodos "used".
// It has no idea that overdue and stats are dead weight.
const { items, isLoading } = useTodos();
```

`TodoList` only uses two of those four properties, but `useTodos` sets up all four.

That's a simplified example, but the pattern is real. Properties pile up in return objects, and without a way to check which ones are used, nobody touches them. I wanted a list of every property that no call site ever destructures.

## Hacking Knip to find it

The first version was a standalone script. It found the issues, but that was about it. A script someone has to remember to run is a script that stops getting run.

Knip already deals with dead code. It has reporters and GitHub integration, and people already use it as part of their workflow. If I could get composable analysis into that same pipeline, it wouldn't be a side project. It'd just be part of how we work.

Knip has a [preprocessor API](https://knip.dev/features/reporters#preprocessors) that lets you inject issues into its pipeline. It isn't designed for this, but as I learned, you _can_ shoehorn composable analysis into the unused exports report. It's very much a hack. It works, though, and composable dead code now shows up where developers already look.

It can't catch everything. If a consumer writes `const todos = useTodos()` without destructuring, the tool bails out, since it can't know which properties get accessed later. I'd rather it miss things than report false positives. A flagged property might also still be used inside the composable, so it's not always a straight deletion. It tells you (or \<Insert AI tool of your choice\>) where to look.

That trade matters for buy-in. If developers see the tool as a hindrance, they'll ignore it. It has to give them the confidence to clean up code a manual check would miss.

## The first run found hundreds of unused properties

The first run worked well, and it left more than a bit of cleanup. There were hundreds of unused properties across the codebase, and some composables had over a dozen each.

When a composable returns 30 properties and only 5 are ever used, that's a signal too. It probably should have been split up a long time ago.

## New dead properties get caught early

The tool is now part of our standard Knip report, so new unused properties get caught before they pile up.

Cleaning up a composable used to mean reading every call site and hoping you didn't miss one. Now the report says what's unused. Developers can trim composables down, and reviewers can trust the tooling instead of a gut feeling.

It helps AI-assisted development too. Agents are reluctant to delete code without strong evidence that it's safe. This report gives them that evidence: a verified list of what's unused.

Smaller composables are easier to understand and refactor, and they do less work at runtime for our users.
