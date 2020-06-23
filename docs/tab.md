The Tab constructor refers to the tabs you open inside the editor. For example, when you open a file it opens a tab.

You can use the tab constructor to show your own content inside a tab.

This will open a tab with "Hello World" as its content:


```javascript
function entry(API){

  const myComponent = () => API.puffin.element`<p>Hello World</p>`

  new API.Tab({
    title: 'My tab',
    component: myComponent
  })
}
```
You must pass an object with the title property and the main component.

Properties:
* component: refers to the puffin component you want to display
* title: refers to the title displayed in the tab itself
* panel (optional): open the tab in a custom panel rather in the current focused one
