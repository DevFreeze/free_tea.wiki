The flutter syntax allows several ways to import packages. When it comes to importing packages from pub.dev, the syntax allows the use of the ^ symbol. In theory this is a nice feature, because it will import the latest version of the package within the minor release range.

Given that there is a package called "cool_package". The available versions are: 2.0.0, 1.2.3 and 1.0.0.

```
cool_package: ^1.0.0 # --> The version 1.2.3 will be imported. Not version 2.0.0
```

```
cool_package: 1.0.0 # --> The version 1.0.0 will be imported. Not version 1.2.3 and also not 2.0.0
```

The problem with this feature is that it is not guaranteed that the package maintainer will adhere to the policy of not introducing breaking changes in minor releases. Problems can even occur, when packages are automatically updated from 1.0.0 to 1.0.1. The debugging can take more time, when it is not clear why the app is suddenly not working anymore. 

To make sure, that the developers know at all time, which version of a package is in use. The ^ should completely be avoided.