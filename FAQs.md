## Common Issues

- `ng-model` does not work with a simple variable on `$scope`.  So `ng-model="animal"` would not work it would need to be `ng-model="model.animal"` or `ng-model="$parent.animal"`.
    