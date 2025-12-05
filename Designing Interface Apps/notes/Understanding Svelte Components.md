---
type: NoteCard
tags:
  - " "
  - 646cffaa
  - ff3e00aa
  - "888"
__titleSort: 1
---

# Understanding Svelte Components

In Svelte, an application is composed of one or more components. A component is a reusable self-contained block of code that encapsulates **HTML**, **CSS**, and **JavaScript** that work together. A svelte component is written into a **.svelte** file.

**.svelte** is a syntax extension for svelte that lets us write **HTML**, **CSS**, and **JavaScript** in one file. This extension is enabled by svelte toolchains.

```js
<script>
  // logic goes here
</script>

<style>
  /* styles go here */
</style>

<!-- markup (zero or more HTML elements) goes here -->
```

In the to-do-sapp that we have created, we already have three main components.

Root component `main.js`: this a the root component that will attach (mount) the app to the HTML.

```js
import './app.css'
import App from './App.svelte'

const app = new App({
  target: document.getElementById('app'),
})

export default app
```

```js
{
  target: document.getElementById('app'),
}
```

The above code will attach the app to the `app` element. Find the app element inside **index.html**.

## App Component

```js
<script>
  import svelteLogo from './assets/svelte.svg'
  import Counter from './lib/Counter.svelte'
</script>

<main>
  <div>
    <a href="https://vitejs.dev" target="_blank" rel="noreferrer"> 
      <img src="/vite.svg" class="logo" alt="Vite Logo" />
    </a>
    <a href="https://svelte.dev" target="_blank" rel="noreferrer"> 
      <img src={svelteLogo} class="logo svelte" alt="Svelte Logo" />
    </a>
  </div>
  <h1>Vite + Svelte</h1>

  <div class="card">
    <Counter />
  </div>

  <p>
    Check out <a href="https://github.com/sveltejs/kit#readme" target="_blank" rel="noreferrer">SvelteKit</a>, the official Svelte app framework powered by Vite!
  </p>

  <p class="read-the-docs">
    Click on the Vite and Svelte logos to learn more
  </p>
</main>

<style>
  .logo {
    height: 6em;
    padding: 1.5em;
    will-change: filter;
    transition: filter 300ms;
  }
  .logo:hover {
    filter: drop-shadow(0 0 2em #646cffaa);
  }
  .logo.svelte:hover {
    filter: drop-shadow(0 0 2em #ff3e00aa);
  }
  .read-the-docs {
    color: #888;
  }
</style>
```

*   Notice import inside \<script> tag
*   Notice there is no export
*   Notice how the component App create put JavaScript, HTML, and CSS together
*   Notice the use of the class to link CSS to parts of the HTML
*   Notice the use of the class to link CSS to parts of the HTML
*   Notice how the component \<Count /> is important and injected in the HTML

## Count Component

```js
<script>
  let count = 0
  const increment = () => {
    count += 1
  }
</script>

<button on:click={increment}>
  count is {count}
</button>
```

*   Notice how JavaScript is placed along with HTML
*   Notice how an event handler is attached to the count button
*   Notice how the variable count is “binded” to the HTML, `count is {count}`

