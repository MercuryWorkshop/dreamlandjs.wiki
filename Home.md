# Why do I want dreamland.js?

Chances are, you might not. How we should render and update HTML on a website is a holy-war level question with countless solutions, [some good](https://svelte.dev/), [some bad](https://htmx.org/). We don't have a filled-out ecosystem, and might not prove to scale well. But if you agree with the following, dreamland.js might just be the best framework to write your next web project in.

### Design Philosiphy
- You should be able to use as little or as much of the framework as you want to
- You should not have to subscribe to any specific build tool
- Abstractions must be optional. Everything should be an HTML element at the end of the day, with normal HTML behavior
- The framework should be **modular**, and not present a burden to the rest of the project


Dreamland.js is an absurdly minimal, opt-in approach for creating **working** declarative UI that reacts to state without the hassle.

# What's it like?

note: for the purposes of easy documentation, all examples will be written with the JSX syntax which is not yet supported in the javascript standard and must use a preprocessor such as tsc, babel, esbuild, etc. This is entirely optional and the tagstring syntax is also supported. an example of JSX syntax looks like
```js
this.counter = 0;
return (
    <button on:click={() => this.counter++}>I have been clicked {use(this.counter)} times!</button>
);
```
whereas the equivalent plain javascript would look like
```js
this.counter = 0;
return html `
    <button on:click=${() => this.counter++}>I have been clicked ${use(this.counter)} times!</button>
`;
```

Which one you choose to use comes down to personal preference, but remember that all examples shown with JSX work in plain javascript.
