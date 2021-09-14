Here we list the open source projects we know of that already integrate with Trusted Types. We also link to the respective code commits to guide future integrations. 

## Complete

* [lit-html](https://lit-html.polymer-project.org/): Supported in [1.3.0](https://lit-html.polymer-project.org/guide/release-notes/1.3.0.html). Uses `lit-html` as a policy name.
* [Polymer](https://github.com/Polymer/polymer/): [Issue](https://github.com/Polymer/polymer/issues/5648)
* [Angular](https://angular.io/): Support launched in version 12.1.1 - [docs](https://angular.io/guide/security#enforcing-trusted-types).
* [webpack](https://webpack.js.org/): Supported in Webpack 5 - use [output.trustedTypes](https://webpack.js.org/configuration/output/#outputtrustedtypes) config option.
* [DOMPurify](https://github.com/cure53/DOMPurify): Supported in 2.0.0 - [Pull request](https://github.com/cure53/DOMPurify/pull/310). Use `RETURN_TRUSTED_TYPE` config setting. 
* [Karma](http://karma-runner.github.io/latest/index.html): Supported in 4.4.0 - [Pull request](https://github.com/karma-runner/karma/pull/3360)
* [Karma-jasmine-html-reporter](https://github.com/dfederm/karma-jasmine-html-reporter): [PR](https://github.com/dfederm/karma-jasmine-html-reporter/pull/32)
* [Visual Studio Code](https://github.com/microsoft/vscode): [bug](https://github.com/microsoft/vscode/issues/103699)
* [FAST](https://fast.design): Use `DOM.setHTMLPolicy` from `@microsoft/fast-element` - [documentation](https://www.fast.design/docs/fast-element/declaring-templates#understanding-bindings)
* [Closure library](https://github.com/google/closure-library): Compile with `--define goog.TRUSTED_TYPES_POLICY_NAME=myPolicyName`  to enable the support. [Commits](https://github.com/google/closure-library/search?q=trusted_types&unscoped_q=trusted_types&type=Commits)
* [Safe Pug templates](https://www.npmjs.com/package/pug-plugin-trusted-types)
* [emscripten](https://github.com/emscripten-core/emscripten): [PR](https://github.com/emscripten-core/emscripten/pull/14962)
* TypeScript type annotations via [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/trusted-types). Use via `npm install --save @types/trusted-types`


## In progress

* [React](https://reactjs.org/): 
   - [x] React doesn't cause Trusted Types violations.
   - [x] Support for Trusted Types values in [dangerouslySetInnerHTML](https://reactjs.org/docs/dom-elements.html#dangerouslysetinnerhtml).
   - [ ] Support for interpolating Trusted Types values to node attributes. Currently behind `enableTrustedTypesIntegration` flag (https://github.com/facebook/react/pull/16157), plan to make this behavior the default (https://github.com/facebook/react/pull/19588).

  To compile react with `enableTrustedTypesIntegration` enabled:
   1.  [Clone & setup](https://reactjs.org/docs/how-to-contribute.html#development-workflow) React
   2. `enableTrustedTypesIntegration = true` in `ReactFeatureFlags.js`
   3. `yarn build react/index,react-dom/index --type=UMD`

* [jQuery](https://jquery.com): [bug](https://github.com/jquery/jquery/issues/4409)
* [VueJS](https://vuejs.org/): [Pull request](https://github.com/vuejs/vue/pull/10491)
* [Next.js](https://nextjs.org/): [bug](https://github.com/vercel/next.js/issues/13228)

Using Trusted Types in your projects? [Let us know](Contact)!