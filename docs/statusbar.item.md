A status bar item is the buttons you see on the bottom bar.

You can create one like:

```javascript
function entry(API){
	new API.StatusBarItem({
		label:'Click me',
		action(){
			console.log('You clicked me :)')
		}
	})
}
```
The action function will be executed on the button click. It has the first argument as the click event.
```javascript
function entry(API){
	new API.StatusBarItem({
		label:'Click me',
		action(e){
			console.log('The click event: ',e)
		}
	})
}
```
