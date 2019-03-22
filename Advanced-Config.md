Here are some examples of changing the recommended configs:

Add this line to the 'rules' section of your `.eslintrc` to report flow warnings.
```js
"flowtype-errors/show-warnings": "warn"
```
Note that flow won't report warnings unless you add this setting to your `.flowconfig`:
```toml
[options]
include_warnings=true
```

Add this line to the 'rules' section of your `.eslintrc` to enforce a minimum percentage of flow coverage per file (optional). Here's an example of enforcing a converage of at least 50%:
```js
"flowtype-errors/enforce-min-coverage": ["error", 50]
```

Add this line to the 'plugins' section of your `.eslintrc`
```js
"flowtype-errors"
```

Add the `@flow` pragma to files that you want to lint
Also make sure that your `.flowconfig` is in the root of your project directory
```js
/**
 * @flow
 */
```

**Step 3. Settings (optional)**

Add this line to the 'settings' section of your `.eslintrc` to force the Flow server to stop after it finishes checking types.

```js
"settings": {
  "flowtype-errors": {
    "stopOnExit": true
  }
},
```