#Angular Directives in TypeScript

Defining a directive in TypeScript is done by defining a class with, at a minimum, a `restrict` property and a `link()` function.

```ts
class AddClassDirective implements angular.IDirective {
	public restrict = 'A';
	
	public scope = {
		list: '@'
	};

	public link: angular.IDirectiveLinkFn = (scope: angular.IScope, element: angular.IAugmentedJQuery, attrs: angular.IAttributes) => {
		element.addClass(scope['list']);
	}
	
	static factory() : () => AddClassDirective {
		var directiveFactory = () => {
			return new AddClassDirective ();
		};
		return directiveFactory ;
	}
}
angular.module('app').directive('addClass', AddClassDirective.factory());
```

##Dependency Injection
In order to cleanly supply Dependency Injection to a TypeScript defined directive, first define a `static factory()` function, which is what to pass to the module's `directive()` function.  The `directive` variable in the example below is defining the function accepting the the injected dependencies.  You may define an `$inject` value on that function for safe minification.

```ts
static factory() {
    var directive = (dataSvc) => {
        return new MyComplexDirective(dataSvc);
    };
    directive.$inject = ['dataService'];
    return directive;
}
```

##Defining a custom Scope

To define a custom scope for your directive, first define an interface with the properties of your directive's scope.

```ts
interface IAddClassScope extends angular.IScope {
    list: string;
}
```

Then declare the first argument of the directive's `link()` function as being of that interface type.

```ts
public link: angular.IDirectiveLinkFn = (scope: IAddClassScope, element: angular.IAugmentedJQuery, attrs: angular.IAttributes) => {
    element.addClass(scope.list);
}
```