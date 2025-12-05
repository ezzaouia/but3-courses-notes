---
type: NoteCard
createdAt: null
viewedAt: 2025-10-01T06:49:27.973Z
---

# Reactivity and State
> Reactivity is a system that enables easy management of the flows of state data and keeps the user interface (UI) and state data in sync with each other.

What we display to the user in a modern web app is based on data (a list of items, products, user info, etc.). This is the data that lives in the app, also called **state**. The data is transformed into and rendered as DOM using [[/notes/Components and Props]]. What we want is that when the data changes, the interface changes automatically as well. To achieve this, we rely on :u[reactive programming].

Reactive programming is the concept of declaratively tracking data streams and triggering changes. This might appear complex but it is not. In modern web, we need this concept of reactivity, to track the state of an app and trigger changes in the UI.

In the modern web, we use the term “data binding”, which is the way to keep the state of the application synchronized with the view or UI (what is displayed in the real DOM). Whenever there is a change in the state, the view gets updated automatically.

![{width=606,height=auto}](attachments/state-sync-ui.png)— Overview of global or local state in sync with the UI

There are two types of data binding: :u[One-way data binding] and :u[Two-way data binding].

In one-way data binding, the data flows in a single direction, from the state to the view. Any changes made to the state will update the view.

In two-way data binding, the data flows in both directions, from the state to the view and from the view to the state. Any changes made to the state or the view will update the other.

We will explore these two types of data binding with react and svelte examples.

:::excalidraw{data='[]'}
:::

