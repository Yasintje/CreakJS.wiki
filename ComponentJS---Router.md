**Using the rout System.**

Routing in ComponentJS has been done clientside this makes rendering smooth and fast.
Every rout is a object this object needs to contain the following.

```js
let homerout = {
    path: "/",
    title: "Home",

    template: `
        <!-- HTML -->
    `,
}

```

The path will be the key that will allow the router to access the rout object. Everytime the rout gets called this object will be gotten and renders in the #App div. The content that will be renderd needs to be in the template string this string needs to contain default HTML or custom components.

Exemple:
```js
let homerout = {
    path: "/",
    title: "Home",

    template: `
        <cjs-nav></cjs-nav>
        <p class="text-dark">Hello, Router 😎</p>
    `,
}

```
```js
class Component extends BaseComponent{
   render(){
      render `<div class="nav"></div>`;
   }
}
```

The routing object can also contain 2 main functions:
```js
let homerout = {
    path: "/",
    title: "Home",

    template: `
        <!-- HTML -->
    `,
    onload: () => {},
    unload: () => {}
}
```

These get triggerd when a rout is loaded or unloaded (before the content and before the content changes);