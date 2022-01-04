**Create components**

A component can be created by creating a new class that extends the BaseComponent.

Exemple:

```js
import BaseComponent from "/src/Base.component.js";

class Counter extends BaseComponent{

    prepare(){
        this.state.count = 0;
    }

    handle(){
        let btn = this.getElement("#btn");
        btn.addEventListener("click", ()=>{
            this.state.count++;
        })
    }

    render(){
        return `
            <h1>Counter</h1>
            <p>${this.state.count}</p>
            <button id="btn">Increment</button>
        `;
    }
}
```
The render function will allow you to render default HTML or custom components in the component it self.

Each component has a this.state this public variable is a obejct that can house variables for you component. Every time the state changes the component changes to.

And last the handle method allowes you to handle events for component elements.


**Registering Components**

To register a component you need to pass a object to the `Component.register({})` this object need to contain a key and value. The key represent the html element name and the value is tge component class.

Exemple:

```js
Component.register({
    "cjs-counter": Counter
})
```

```html
<cjs-counter></cjs-counter>
```















