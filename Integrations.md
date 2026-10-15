Here we list the open source projects we know of that already integrate with Trusted Types. We also link to the respective code commits to guide future integrations. 

## Complete

| Project | Version | Policy name | Notes | Links
|---|---|---|--|--|
| [Angular](https://angular.io/) | 12.1.1 |`angular`, `angular#unsafe-bypass`, `angular#unsafe-jit`, `angular#bundler`|  | [docs](https://angular.io/guide/security#enforcing-trusted-types), [whitepaper](https://research.google/pubs/pub50513/)
| [Angular Components](https://github.com/angular/components) | | `angular#components` | | [PR](https://github.com/angular/components/pull/23140)
| [Closure library](https://github.com/google/closure-library) | | `goog#html`, `goog#base`, `goog#base#devonly#eval` | Policy name configurable with `--define goog.TRUSTED_TYPES_POLICY_NAME=foo` | [Commits](https://github.com/google/closure-library/search?q=trusted_types&unscoped_q=trusted_types&type=Commits)
| [CodeMirror](https://github.com/codemirror/CodeMirror/) | | n/a (no violating code) | | [PR](https://github.com/codemirror/CodeMirror/pull/6747)
| [DOMPurify](https://github.com/cure53/DOMPurify) |2.0.0 | `dompurify` with optional suffix | Use `RETURN_TRUSTED_TYPE` config setting | [PR](https://github.com/cure53/DOMPurify/pull/310) 
| [emscripten](https://github.com/emscripten-core/emscripten) | | `emscripten#workerPolicy1`, `emscripten#workerPolicy2`, `emscripten#workerPolicy3` | Use `TRUSTED_TYPES=1` setting| [PR](https://github.com/emscripten-core/emscripten/pull/14962)
| [FAST](https://fast.design) | | User-created | Pass a policy through `DOM.setHTMLPolicy` from `@microsoft/fast-element` | [Documentation](https://www.fast.design/docs/fast-element/declaring-templates#understanding-bindings)
| [Highcharts](https://highcharts.com) | 9.3.2 | `highcharts` | | [Changelog](https://www.highcharts.com/blog/changelog/) 
| [jQuery](https://jquery.com/)| 4.0.0 | n/a (no violating code) | jQuery accepts Trusted Types objects in functions that modify HTML (e.g. `.html()`) | [Issue](https://github.com/jquery/jquery/issues/4409)
| [Karma](http://karma-runner.github.io/latest/index.html) |4.4.0 | `karma`| | [PR](https://github.com/karma-runner/karma/pull/3360)
| [Karma-jasmine-html-reporter](https://github.com/dfederm/karma-jasmine-html-reporter)|1.4.2 | `karma-jasmine-html-reporter` | | [PR](https://github.com/dfederm/karma-jasmine-html-reporter/pull/32)
| [lit-html](https://lit-html.polymer-project.org/)| [1.3.0](https://lit-html.polymer-project.org/guide/release-notes/1.3.0.html) | `lit-html`
| [Polymer](https://github.com/Polymer/polymer/) | | `polymer-html-literal`| | [Issue](https://github.com/Polymer/polymer/issues/5648)
[React](https://react.dev/) | [19.3.0](https://github.com/facebook/react/releases/tag/v19.3.0) | n/a (no violating code) | Preserves Trusted Types objects passed to `dangerouslySetInnerHTML` and HTML/SVG/URL attributes | [PR](https://github.com/facebook/react/pull/35816)
 | [Safe Pug templates](https://www.npmjs.com/package/pug-plugin-trusted-types)
| [Safe Pug templates](https://www.npmjs.com/package/pug-plugin-trusted-types) 
| [safevalues](https://github.com/google/safevalues) | | `google#safe` 
| [Visual Studio Code](https://github.com/microsoft/vscode) / [Monaco Editor](https://microsoft.github.io/monaco-editor/) | |  | | [Issue](https://github.com/microsoft/vscode/issues/103699)
| [webpack](https://webpack.js.org/) | 5.37.0 | Defined in `output.uniqueName` |  Use [output.trustedTypes](https://webpack.js.org/configuration/output/#outputtrustedtypes) config option.

* TypeScript type annotations via [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/trusted-types). Use via `npm install --save @types/trusted-types`


## In progress

* [VueJS](https://vuejs.org/): [Pull request](https://github.com/vuejs/core/pull/10844)
* [Next.js](https://nextjs.org/): [bug](https://github.com/vercel/next.js/issues/13228)

Using Trusted Types in your projects? [Let us know](Contact)!