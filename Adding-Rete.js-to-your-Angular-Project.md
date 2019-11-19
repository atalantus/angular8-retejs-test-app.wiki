This page explains how you can add support for [Rete.js](https://rete.js.org) to your Angular app.

### 1. Adding additional dependencies
Rete.js uses [custom elements](https://angular.io/guide/elements) to display its nodes inside the angular environment. To use custom elements you need to install the dependency `ng add @angular/elements` if you haven't already.

Install the Rete.js dependencies with `npm install rete rete-angular-render-plugin rete-connection-plugin`.

Lastly, run `npm install babel-polyfill --save-dev` to install additional polyfill functionality.

### 2. Configuring Angular project
Make sure your `target` property inside your `tsconfig.json` is set to `"es2015"`. (When using Angular cli version 8 or greater this should already be set)

Add `import 'babel-polyfill';` to the Browser Polyfills section inside the `polyfills.ts` file.

### 3. Adding Rete.js
// TODO

