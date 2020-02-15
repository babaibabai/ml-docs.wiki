Rules for naming and using prefixes in projects.

Note: [Official Angular general naming guidelines](https://angular.io/guide/styleguide#general-naming-guidelines)

# Project name and prefix
1. Choose an informed name for the project in angular.json file.
1. Create project prefix based on meaningful name for each projects in angular.json file, and don't use default project prefix "app".
```
"projects": {
  "mentor-ui": {
    "prefix": "ml"
  },
  "mentor-ui-e2e: {
    "prefix": "ml"
  }
  ...
}
```

# Class name prefix and component selector
Use same project prefix in name and component selector

**Example:** **Ml**SomeComponent, **Ml**SomeAnotherComponent, **Ml**SomeService, **Ml**UserModel
```
@Component({
  selector: 'ml-user-modal',
  ...
}

export class MlUserModalComponent {
}
```

# Directive selector
Use same project prefix in directive selector in camelCase
```
@Directive({
  selector: '[mlSelectTrigger]',
  ...
}

export class MlSelectTriggerDirective{
}
```

# Interface name prefix
Use same project prefix in interface name and don't use prefix "I"

**Example:** MlSomeInterface

```
export interface MlSomeInterface {
}
```

# Type name prefix
Use prefix "T" and same project prefix in type name

**Example:** TMlSomeInterface

```
export type TMlUserGroupUnion = MlBaseUserModel | MlGroupModel;
```

# HTML Class name prefix
Use same project prefix in all classes name but don't use prefix in variables name

**Example:** .ml-some-class

```
$full-width: 100%;

.ml-some-class {
  width: $full-width;
}
```