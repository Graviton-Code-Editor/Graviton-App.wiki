StaticConfig is a reactive object with the user's configurations, such as theme preference. It also manages various events.

You can access it's data but I don't recommend you to modify them since they are user's preferences except it's really needed.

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
