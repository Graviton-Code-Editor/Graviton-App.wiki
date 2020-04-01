StaticConfig is a reactive object with the user's configuration, such as their theme preference. It also manages various events.

You can access its data, but I don't recommend you modify them except if its really needed since they are the user's preferences.

```javascript
function entry(API){
	console.log(API.StaticConfig.data.theme) //Night
}
```
This will print the user's theme preference name


As said, it also manages some events:


You can also bind events to a specific keyword.

```javascript
function entry(API){
	API.StaticConfig.keyChanged('theme',()=>{
		console.log('A new theme has been selected')
	})
}
```
