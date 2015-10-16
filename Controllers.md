#Controllers in TypeScript

Creating Angular.js Controllers in TypesScript is likely the easiest place to get started when learning Angular/TypeScript development.

In order to define a controller, simply create a class:

```ts
export class MyController {
    public static $inject = ['myService'];

    public myData: any[];
    public hello = "Hello";
    public message: string;

    constructor(private mySvc: IMyService) {
        this.message = hello + ", World!";
    }

    public getData() : any[] {
        this.mySvc.getData().then((data) => {
            this.myData = data;
        });
    }
}
angular.module('app').controller('myController ', MyController);
```

There are a few things to note here.

First, the constructor of the class defines what dependencies the controller has.  Angular injects these dependencies into your controller when the controller is instantiated.

Second, when registering your controller with a module, because TypeScript classes compile to functions, all that is required is passing in the name of the class.

If you would like to give your dependencies names that do not match their registered names, you can include a `static $inject` property, setting it to an array of `string`s, specifying the dependency identifiers.

> Note that this structure requires the use of the "controller as" syntax in your views.  More on that later.

##Class Scope Modifiers and Controllers
Because members in TypeScript classes are public by default, it is not necessary to specify the `public` modifier for members that need to be accessed in the view.  However, specifying members as `private` **will** prevent Angular from accessing those members.  There is no inherent benefit to a private member in a controller class, but if you notice a value in your view seems missing, this may be the culprit.

##Arrow Syntax and Scope
One of TypeScript's nice features is the ES6-style "arrow syntax" for functions.  Understanding the scope implications of this syntax vs using vanilla `function`s is critical when using TypeScript to define Angular objects.  Depending on the surrounding scope, you may find that using the `function` keyword instead of the arrow syntax will cause odd scope issues, including having `this` set to the `Window` object.

```ts
class Foo
    private bar() {
        this.dataService.getData().then(data => {
            // `this` is this instance
            this.data = data;
    });
    private wrong() {
        this.dataService.getData().then(function(data) {
            // `this` is Window!
        });
    }
}
```
Despite these potential problems, as long as you stick to the arrow syntax anywhere inside a class, you'll be just fine.

##TypeScript, `$scope`, and "Controller As"
Due to the differences between using `$scope` and the "controller as" syntax, the code and descriptions here are assuming you are using the "controller as" syntax.  However, using `$scope` changes this very little.  In order to utilize `$scope` in these examples, simply pass it in as a dependency, and refer to it within the class via the `this` keyword.

```ts
export class MyController {
    public static $inject = ['$scope'];

    constructor(private scope: angular.IScope) { }

    public setVar(val: any) : void {
        this.scope['somevar'] = val;
    }
}
```

I've avoided using `$scope` in these examples, for many reasons, but primarily because `this.myVar` is a bit more succinct than `this.$scope['something']`.

###Strongly Typed `$scope`
When using `$scope` in controller classes, there is no way to know the type of the variables being accessed.  A way around this is to define a custom scope that implements `angular.IScope`.

```ts
interface IMyControllerScope implements angular.IScope {
    message: string;
}
// in MyController
constructor(private scope: IMyControllerScope) { }
```

This approach will allow you to define the types of the items in `$scope`, refer to them with the dot operator, and have TypeScript enforce the type rules for those members.

#####Further Reading:
- Controllers in the [Angular Docs](https://docs.angularjs.org/guide/controller)
- Classes in the [TypeScript Docs](http://www.typescriptlang.org/Handbook#classes)