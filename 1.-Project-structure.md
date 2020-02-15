**Project structure based on [NX schematics (Nrwl)](https://nx.dev/angular/getting-started/what-is-nx)**

**Highly recommended use this structure fro all new Projects**

# Project structure
### Page module
* Page module created when you need to create a page, while this page has its own routing and can connect dynamically (lazy loading).
* A module can contain other modules if it is necessary to group entities (services, models, components, etc.) by a specific domain and at the same time these entities are not used in other page and shared modules.

**Important:** the page module, cannot use the entities of another page module, it can connect another page module only through routing (lazy-loading).

### Core module
* A core module is a module that contains services, models, mappers, guards, stores, actions, mediators, constants, interfaces that are necessary for the application to work regardless of routing, and which are connected via provideIn: 'root'.

### Libs
*  When do I need to take out a module in libs? If you need to use the module in several applications, it is taken out to libs.
**Important:** applications should not use each other's entities (services, models, components, etc.)

* **CoreLib** - This is a library that contains entities (facades, services, models, interfaces, constants, etc.) that are characteristic for the entire platform.

* **Plugins** - Each plugin must will created as lib and setting up for building to package with ng-packagr 

### Project structure scheme 
```
[apps]
- [some-app-1]
  - [src]
    - [app]
      - [page-module-1]
      - [page-module-2]
      - [page-module-3]
      ...

- [some-app-2]
  - [src]
    - [app]
      - [core] // Contains services (api.services, stores, mappers and etc.)
               // what included in app one time and has provideIn: 'root'
          - [actions]
          - [guards]
          - [interceptors]
          - [mappers]
          - [models]
          - [services]
          - [states]
  
      - [page-module-1] // Module contain domain specific entities
          - [actions]
          - [components]
          - [containers]
          - [constants]
          - [directives]
          - [guards]
          - [mappers]
          - [mediators]
          - [models]
          - [pipes]
          - [resolvers]
          - [services]
          - [states]
          - [inner-module-1]
          - [inner-module-2]
          - page-module-1.component.html
          - page-module-1.component.less
          - page-module-1.component.ts
          - page-module-1.module.ts
          - page-module-1.routing.ts
  
      - [page-module-2]
  
      ...

    - tsconfig.app.json
    - tslint.json

[libs]
  - [feature-lib] // module used by multiple app
                  // and contain domain or feature specific entities
    - [actions]
    - [assets]
    - [components]
    - [constants]
    - [directives]
    - [mappers]
    - [models]
    - [services]
    - [stores]
    - [inner-module-1]
    - [inner-module-2]

    ...

    - index.ts
    - feature-lib.module.ts
    - global.d.ts
    - index.ts
    - karma.conf.js
    - styles.less
    - variables.less
    - test.ts
    - tsconfig.json
    - tslint.json

  - [utils]
    - array.util.ts
    - string.util.ts
    - index.ts
    ...
```
# Module structure
```
[some-module]
    - [actions]
	- some.actions.ts
	- [components]
		- [some]
			- some.component.ts
			- some.component.html
			- some.component.less
    - [containers] 
		 - [some-container]
		        - some-container.component.ts
			- some-container.component.html
			- some-container.component.less
	- [constants]
		- some.constant.ts
	- [directives]
		- some.directive.ts
	- [guards]
		- some.guard.ts
	- [mappers]
		some.mapper.ts
	- [models]
		- some.model.ts
	- [mediators]
		- [local]
			- some.local.mediator.ts
		- [server]
			- some.server.mediator.ts
	- [resolvers]
		- some.resolver.ts
	- [services]
		- some.service.ts
	- [states]
        - [domain]
		- domain.state.ts
                - domain.actions.ts
                - domain.selectors.ts
                - domain.operators.ts
                - domain.interface.ts
	
    - [inner-module-1]
    - [inner-module-2]
	- some-module.component.html
	- some-module.component.less
	- some-module.component.ts
	- some-module.module.ts
	- some-module.routing.ts
    - index.ts
```