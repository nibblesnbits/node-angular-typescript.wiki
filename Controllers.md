#Controllers in TypeScript

Creating Angular.js Controllers in TypesScript is likely the easiest place to get started when learning Angular/TypeScript development.

In order to define a controller, simply create a class:

```ts
export class MyController {
    public static $inject = ['myService'];

    public myData: any[];
    public message = "Hello, World!";

    constructor(private mySvc: IMyService) {

    }

    public getData() : any[] {
        this.mySvc.getData().then((data) => {
            this.myData = data;
        });
    }
}
```

There are a few things to note here.

First, the constructor of the class defines what dependencies the controller has.  Angular injects these dependencies into your controller when the controller is instantiated.

If you would like to give your dependencies names that do not match their registered names, you can include a `static $inject` property, setting it to an array of `string`s, specifying the dependency identifiers.

> (more to come)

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

###Strongly Typed Scope
When using `$scope` in controller classes, there is no way to know the type of the variables being accessed.  A way around this is to define a custom scope that implements `angular.IScope`.

```ts
interface IMyControllerScope implements angular.IScope {
    message: string;
}
// in MyController
constructor(private scope: IMyControllerScope) { }
```

This approach will allow you to define the types of the items in `$scope`, refer to them with the dot operator and have TypeScript enforce the type rules for those members.