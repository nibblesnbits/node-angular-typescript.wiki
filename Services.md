#Angular Services in TypeScript

Defining Angular services in TypeScript is as simple as defining an interface and a class:

```ts
export interface IDataService {
    getData(): angular.IPromise<any[]>
}

class DataService implements IDataService {
    public static $inject = ['$http'];

    constructor(private $http: angular.IHttpService) { }

    public getData(): angular.IPromise<any[]> {
        return this.$http.get("/api/data").then((resp: angular.IHttpPromiseCallbackArg<any[]>) => {
            return resp.data;
        });
    }
}

angular.module('app').service('dataService', DataService);
```

Since defining a service in traditional JavaScript is done by simply returning an object with properties, simply defining public members is sufficient.

Strictly speaking, defining an interface is not necessary, but is common practice.  When specifying the type in other code, it is common to specify the interface rather than the concrete class