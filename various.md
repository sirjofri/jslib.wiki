# various.js

This is a collection of useful functions/modifications to use with javascript.

## `HTMLCollection.prototype.foreach()`

With this function you can use a simple form of a `foreach` functionality with HTMLCollections. Now you can:

	document.getElementsByTagName("div").foreach(callback);
	document.getElementsByClassName("myclass").foreach(callback);

	document.getElementsByTagName("div").foreach(function(el) {
		el.style.backgroundColor = "red";
	});

`callback` is a function that receives (for now) one parameter, which is one of the elements.
