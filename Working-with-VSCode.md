If you are using VSCode, use these recommended configurations and settings:

### Vue development
I strongly recommend you install [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) and when you do, you must enable these settings for a good development experience:

* Vetur > Experimental: Template Interpolation Service
* Vetur > Validation: Interpolation 
* Vetur > Validation: Template Props

### Running and debugging insude VSCode.

To run the server and unit tests in VSCode, add these entries to `.vscode/launch.json`

```
{
  "name":"Run Server",
  "type":"node",
  "request":"launch",
  "protocol":"inspector",
  "cwd":"${workspaceRoot}",
  "runtimeExecutable":"${workspaceRoot}/node_modules/.bin/ts-node-dev",
  "args":[
      "${workspaceRoot}/src/server.ts"
  ],
  "restart":true,
  "sourceMaps": true,
  "outFiles": ["**/*", "!build/**"]
},
{
  "name": "Run Single Unit Test",
  "program": "${workspaceFolder}/node_modules/ts-mocha/bin/ts-mocha",
  "request": "launch",
  "type": "pwa-node",
  "args": [
    "${file}",
    "-r",
    "tests/utils/setup.ts",
    "-p",
    "tests/tsconfig.json",
    "--no-timeouts",
  ],
  "outFiles": ["**/*", "!build/**", "!node_modules/**"],
},
```

"Run Single Unit Test" runs the test that your editor has focus on.