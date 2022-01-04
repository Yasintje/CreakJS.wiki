**Using the route System.**

Routing in ComponentJS has been done clientside this makes rendering smooth and fast.
Every route is a object this object needs to contain the following.

```js
let homeroute = {
    path: "/",
    title: "Home",

    template: `
        <!-- HTML -->
    `,
}

```

The path will be the key that will allow the router to access the route object. Everytime the route gets called this object will be gotten and renders in the #App div. The content that will be renderd needs to be in the template string this string needs to contain default HTML or custom components.

Example:
```js
let homeroute = {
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
let homeroute = {
    path: "/",
    title: "Home",

    template: `
        <!-- HTML -->
    `,
    onload: () => {},
    unload: () => {}
}
```

These get triggerd when a route is loaded or unloaded (before the content changes);

**Route params**

A route can contain params that can be accessed using the onload function.

Example:
```js
let aboutroute = {
    path: "/about/:id",
    title: "about",

    state: {},

    onload: ({ id }) => {
        console.log("About page 🧱");
        console.log(`id: ${id} 🔥`);
        
        ABOUT.state["id"] = id;
    },


    template: `
        <nav class="nav">
            <a href="/" data-link>Home</a>
            <a href="/about/${Math.floor(Math.random() * 10)}" data-link>About</a>
        </nav>
        <cjs-todo id="{{ state.id }}"></cjs-todo>
    `
}

```

All data can be stored in the state object and be accessed later for usage.

**Registring a route**

To register a route just add a routing object to the route variable.

Example:

```js
let router = new Router("#App", [
    homeroute,
]);

router.start(); // starts the routing system
```