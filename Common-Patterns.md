#More Common Angular/Typescript Patterns

Some other common patterns used in this reference project include `ui-router` configuration, module management, and global constant handling.

##AngularUI Router Configuration

The pattern used for `ui-router` configuration in the project is based around keeping the controller and state code within the same file.

```ts
module myApp {
    angular.module('shellModule', [
        'ui.router'
    ])
    .config(ShellStateConfiguration);
  
    function ShellStateConfiguration($stateProvider: ng.ui.IStateProvider) {
        $stateProvider
            .state("app", {
                abstract: true,
                url: '/',
                templateUrl: 'app/layout/shell.html',
                controller: ShellController,
                controllerAs: 'shell'
            });
    }
    ShellStateConfiguration.$inject = ['$stateProvider'];

    class ShellController {
        
        public static $inject = ['authService'];
        
        constructor(private authService: IMyAuthService) { }
    }
}
```

By defining the state configuration and controller in the same file, we can easily locate and modify both inter-dependent components and ensure consistency between them.