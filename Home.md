# Why do I want dreamland.js?

Chances are, you might not. How we should render and update HTML on a website is a holy-war level question with countless solutions, [some good](https://svelte.dev/), [some bad](https://htmx.org/). We don't have a filled-out ecosystem, and might not prove to scale well. But if you agree with the following, dreamland.js might just be the best framework to write your next web project in.

### Design Philosophy
- You should be able to use as little or as much of the framework as you want to
- You should not have to subscribe to any specific build tool, or any build tool at all
- Abstractions must be optional. Everything should be an HTML element at the end of the day, with normal HTML behavior
- The framework should be **modular**, and not present a burden to the rest of the project
- virtual-dom is bloat

Dreamland.js is an absurdly minimal, opt-in approach for creating **working** declarative UI that reacts to state without the hassle.

# What's it like?
Starting with the basics, everything is an html element.
```jsx
let button = <button class="some-button">content here!</button>;
document.appendChild(button);
```

There are functional components, and those too are plain HTML elements

```jsx
function ButtonComponent(){
    return (
        <div>
            <button>{this.children}</button>
        </div>
    )
}

let element = <ButtonComponent>Button Text<ButtonComponent/>;
console.log(element); // HTMLDivElement...
```

> [!NOTE]  
> Unlike React, all components are only fully executed once per creation, so you are safe adding code with potential side-effects.

# Data Modeling / Reactivity
Let's look back at the counter example.

For any member variables inside a stateful context, reactivity will work automatically. Pass one into `use` to specify that you want it to react to state changes.
```js
function App() {
  this.counter = 0;
  return (
    <div>
      <button on:click={() => this.counter++}>Click me!</button>
      <p>
       {use(this.counter)}
      </p>
    </div>
  );
}
```
Whenever `counter` is updated, either from inside the component, from a parent component, or from devtools, the specific elements that depend on the value precisely update to reflect the new value with minimal overhead.

The `this` context of a functional component will always be stateful. If you don't like functional components or want to create a global state object, see the Reactivity section.

> [!NOTE]  
> for the purposes of easy documentation, all examples will be written with the JSX syntax which is not yet supported in the javascript standard and must use a preprocessor such as tsc, babel, esbuild, etc.
> This is entirely optional and the tagstring syntax is also supported, meaning you do not need any build step whatsoever to use this.
An example of JSX syntax looks like
```js
this.counter = 0;
return (
    <button on:click={() => this.counter++}>I have been clicked {use(this.counter)} times!</button>
);
```
Whereas the equivalent plain javascript would look like
```js
this.counter = 0;
return html `
    <button on:click=${() => this.counter++}>I have been clicked ${use(this.counter)} times!</button>
`;
```

Which one you choose to use comes down to personal preference, but remember that all examples shown with JSX work in plain javascript.
