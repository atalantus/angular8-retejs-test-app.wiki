This page explains how you can add support for [Rete.js](https://rete.js.org) to your Angular app.

### 1. Adding additional dependencies
Rete.js uses [custom elements](https://angular.io/guide/elements) to display its nodes inside the angular environment. To use custom elements you need to install the dependency `ng add @angular/elements` if you haven't already.

Install the Rete.js dependencies with `npm install rete rete-angular-render-plugin rete-connection-plugin`.

Lastly, run `npm install babel-polyfill --save-dev` to install additional polyfill functionality.
