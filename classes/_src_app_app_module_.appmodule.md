# Class AppModule
Application entry point constructor  function  name Application
description @Module is used to define application entry point class
### Implements* IAfterConstruct
## Index### Properties* [logger](_src_app_app_module_.appmodule.html#logger)* [router](_src_app_app_module_.appmodule.html#router)### Methods* [afterConstruct](_src_app_app_module_.appmodule.html#afterconstruct)## Properties### logger: Logger
param  description
Logger service
* Defined in src/app/app.module.ts:23### router: Router
param  description
Router service
* Defined in src/app/app.module.ts:31## Methods### afterConstruct(): void function  name Application#afterConstruct
description
After construct use injected values to define some behavior at entry point
Defining main route, all routes are processed
* Defined in src/app/app.module.ts:41#### Returns: void
Generated using [TypeDoc](http://typedoc.io)