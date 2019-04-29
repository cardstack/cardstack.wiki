We aim to gradually migrate this project from JavaScript to TypeScript.

## Step by step

1. Rename the JavaScript file extension to `.ts`
2. If you have `yarn compile --watch running`, you should see the built files created in the file tree. Do not commit them.
3. Add the built filenames explicitly to the top-level `.gitignore` file. Any gitignored files will not be linted.
4. If the file depends on JSON:API, import types from [jsonapi-typescript](https://github.com/mike-north/jsonapi-typescript), which is already installed as a dependency of the monorepo.
5. If you skip over any types that should be declared in later refactors, import the `todo-any` type from `plugin-utils` and use it instead of `any`. This way, we can easily search for places to update as we change more files into TypeScript. Save "any" for things that are fine to stay un-typed. See the example below.
6. Use [CommonJS style](https://www.typescriptlang.org/docs/handbook/modules.html#export--and-import--require) for  exporting pre-existing modules until we have converted more of the project. See example below. If you are making a new module, use regular JavaScript modules.

### Using `todo-any`

```ts
import { todo } from '@cardstack/plugin-utils/todo-any';

interface PrivateOperations {
  sourceId: string;
  sourcesUpdate: todo;
  nonce: Number | null;
}
```

### CommonJS exports for TS

```ts
class Operations {
  ...
};

export = Operations;
```

To use this module in another TypeScript file, use:

```ts
import moduleName = require("path/to/module")
```

To import in un-converted JavaScript files, use `require` as usual.