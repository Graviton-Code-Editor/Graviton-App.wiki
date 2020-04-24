A status bar item is one of the buttons you see on the bottom bar.

You can create one like:

```javascript
function entry(API){
	new API.StatusBarItem({
		label: 'Click me',
		action(){
			console.log('You clicked me :)')
		}
	})
}
```
The action function will be executed when the button is clicked. The first argument is the click event.
```javascript
function entry(API){
	new API.StatusBarItem({
		label: 'Click me',
		action(e){
			console.log('The click event: ',e)
		}
	})
}
```
