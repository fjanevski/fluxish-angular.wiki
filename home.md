#  deals-core-app
# deals_core_app
Deals core application used for bootstrap and sharing all of the code that is same for every deals app. This project serves as a starting point for every deals application
# Installation && Building of project
The process for starting any deals app in composed into multiple steps:
* Installation of npm libraries: npm i
* Bootstrapping of specific app: npm run bootstrap travel or gulp bootstrap --project travel
Example how to initialize travel app:
```
npm i
npm run bootstrap travel
```
With the bootstrap command you are going to nest a git repo inside of src/app folder structure. If you want to insert another git repo you will need to use another keyword, for example lifestyle (gulp bootstrap --project lifestyle). These keywords are defined into projectconfig.js where you are able to specify another project or change urls.
The whole project and dependency is based on [typeix](https://github.com/igorzg/typeix) framework.
Core project will contain only the generic modules that can be use in any project. The app repo will contain specific business logic divided into pages (logical modules) for the targeted project.
After bootstraping of the app you will be able to build it. In order to do that you need to run the command:
```
npm run build
```
This will execute multiple small gulp tasks in order to be able to run the project. These steps are:
* clean the project
* linting using tslint
* compiling the project from typescript to javascript
* copying the nunjucks HTML files into ./build folder
* transpile SCSS files into CSS files
In order to run the project after you have finished with the previous steps you need to run the start command:
```
npm run serve
```
This will bootstrap the project on localhost:9000/ according bootstrap.js file
Additionally you can run:
```
npm run starta
```
This will triger the build process and will start the application after that.
# Organization
Cuponation
# Index
* *[Globals](globals.html)** ["application"](modules/_application_.html)* ["bootstrap"](modules/_bootstrap_.html)* ["src/app/app.module"](modules/_src_app_app_module_.html)* ["src/app/home/home.controler"](modules/_src_app_home_home_controler_.html)* ["src/app/home/home.controller.get"](modules/_src_app_home_home_controller_get_.html)* ["src/app/home/home.module"](modules/_src_app_home_home_module_.html)* ["src/common/assets/assetController"](modules/_src_common_assets_assetcontroller_.html)* ["src/common/assets/assets"](modules/_src_common_assets_assets_.html)* ["src/common/http/http.module"](modules/_src_common_http_http_module_.html)
Generated using [TypeDoc](http://typedoc.io)