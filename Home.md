# Welcome to the Javascript-save-arguments-into-a-variable- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-modifying-arguments-object-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-binding-/wiki)
***

The Javascript object [_**arguments**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Functions/arguments) should work [**function-scoped**](https://github.com/Incrementis/Javascript-variable-hoisting-/wiki) oriented. Here follows an example:

```javascript
function g()
{
	function f()
        {
		for(var i = 0; i < arguments.length; i++)
                {
			console.log(arguments[i]);
		}
	}
        
        //Calling f
        f();
}

//Outputs: undefined
g(1,2,3,4,5);
```
By analysing the listing above, it should be said that _**arguments**_ in the nested function _**f**_ works only for this function. This should be the reason why _**g(1,2,3,4,5)**_ outputs _**undefined**_ . To output the arguments _**(1,2,3,4,5)**_ with the object _**arguments**_ the code could look like as follows:

```javascript
function g()
{
    //Object "arguments" here belongs to the function g()
    for(var i = 0; i < arguments.length; i++)
    {
    	console.log(arguments[i]);
    }

    function f()
    {
        //Object arguments here belongs to the function f()
	for(var i = 0; i < arguments.length; i++)
        {
		console.log(arguments[i]);
	}
    }

    f();

}

//Outputs: 1,2,3,4 and 5
g(1,2,3,4,5);
```

:closed_book: It should be possible to give the arguments of _**g**_ to the function _**f**_ by saving  _**g**_'s object _**arguments**_ to a variable as the following example should show:

```javascript
function g()
{
	var parameters = arguments;

	function f()
        {
		for(var i = 0; i < parameters.length; i++)
                {
			console.log(parameters[i]);
		}
	}

	f();
}

//Outputs: 1,2,3,4 and 5
g(1,2,3,4,5);
```
Again, the last listing should work, because Javascript should be [**function-scoped**](https://github.com/Incrementis/Javascript-variable-hoisting-/wiki).

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-save-arguments-into-a-variable-/blob/master/wiki_images/Figure1.gif)

* 🅱️ utton "_<<_" should change to the previous image
* 🅱️ utton "_>>_" should change to the next image

To use the project just download the files and execute "**index.html**".
Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.