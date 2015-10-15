#Controllers in TypeScript

Creating Angular.js Controllers in TypesScript is likely the easiest place to get started when learning Angular/TypeScript development.

In order to define a controller, simply create a class:

```ts
class MyController {
    public static $inject = ['myService'];

    public myData: any[];

    constructor(private myService: IMyService) {

    }

    public getData() : any[] {
        this.myService.getData().then((data) => {
            this.myData = data;
        });
    }
}
```

