---
title: "Experimental Features"
description: "Use experimental Taiko features such as Firefox and TypeScript support."
---
## Firefox support

To launch Taiko with firefox:

* Download and install [firefox nightly](https://www.mozilla.org/en-US/firefox/all/#product-desktop-nightly)
* Set TAIKO_BROWSER_PATH to firefox nightly's executable.
 ```
 TAIKO_BROWSER_PATH="/Applications/Firefoxnightly.app/Contents/MacOS/firefox" npx taiko
 ```

A few known issues

* Highlighting element on action is set to false as overlay domain is not supported
* `openTab/closeTab` does not work as expected since `New` is not available in firefox yet
* Autofocus on first input field does not happen
* `file:// protocol` does not emit events
* `waitFoNavigation` does not wait for network calls and frame loads

## Moli support

Taiko can connect to a local [Moli](https://github.com/lexmount/moli) browser with `openBrowser({ host, port })`. This support is experimental. The example adds a task to [Taiko’s Todo app](https://todo.taiko.dev) and checks that it appears in the list.

Start Moli with real-time layout and resource loading enabled:

```sh
moli serve --host 127.0.0.1 --port 9333 --realtime --resource
```

In another terminal, install Taiko in your example directory. Skip the Chromium download since Moli is already running:

```sh
TAIKO_SKIP_CHROMIUM_DOWNLOAD=true npm install --save-dev taiko@1.5.2
```

Save this script as `moli-todo.cjs`:

```js
const assert = require('node:assert/strict');
const {
  openBrowser, closeBrowser, goto, write, into, textBox, press, $
} = require('taiko');

async function testTodo() {
  await openBrowser({ host: '127.0.0.1', port: 9333 });
  try {
    await goto('https://todo.taiko.dev');
    const task = `Try Taiko with Moli ${Date.now()}`;
    await write(task, into(textBox('What needs to be done?')));
    await press('Tab'); // The Todo app saves the task when the input loses focus.
    assert.ok((await $('.todo-list').text()).includes(task), 'Expected the task in the list');
    console.log('Todo added');
  } finally {
    await closeBrowser();
  }
}

testTodo().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

Run `node moli-todo.cjs`. A passing run prints `Todo added`.

## TypeScript Support

When using Gauge together with Taiko with [gauge-ts](https://github.com/BugDiver/gauge-ts/) 
using

    npm install @getgauge/cli
    gauge init ts

You can optionally configure your project to use our experimental type definitions. 
Edit your `tsconfig.json` and add the following lines:

    {
        "compilerOptions": {
            // gauge-ts default configuration here
            // add experimental taiko TypeScript Type Definition folder to the project
            "typeRoots": ["node_modules/@types", "node_modules/taiko/types"],
            // use taiko types in the project
            "types": ["node", "taiko"]
        }
    }
