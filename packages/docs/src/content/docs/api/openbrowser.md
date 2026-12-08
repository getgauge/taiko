---
title: "openBrowser()"
description: "Launches a browser with a tab. The browser will be closed when the parent node.js process is closed.<br> Note : `openBrowser` launches the browser in headless mode by default, but when `openBrowser` is called from [repl](/api/repl/) it launches the browser in headful mode. **Connecting to a remote browser** When `host`, `port`, or `target` is supplied, Taiko connects to an existing browser instead of launching one. Taiko uses [chrome-remote-interface](https://github.com/cyrus-and/chrome-remote-interface), which expects the remote endpoint to expose Chrome's DevTools HTTP discovery API on `host` and `port`. The endpoint must provide: - `GET /json/protocol` - the Chrome DevTools Protocol description. Taiko requests this before opening the WebSocket connection. - `GET /json/list` - the list of available targets, when `target` is omitted or is a target ID. The discovery requests use HTTP, or HTTPS when `secure` is `true`. `target` can be a target ID or a full WebSocket debugger URL such as `wss://chrome.example.com/devtools/browser/<id>`. A WebSocket URL skips `/json/list`, but it does not remove the `/json/protocol` requirement: Taiko still needs the protocol description before it can open the WebSocket. This means a forwarding proxy or DevTools host that exposes both `/json/*` and the WebSocket endpoint works, while a hosted browser that provides only a single authenticated WebSocket URL does not work with the default configuration because Taiko cannot fetch `/json/protocol`."
---

Launches a browser with a tab. The browser will be closed when the parent node.js process is closed.<br>
Note : `openBrowser` launches the browser in headless mode by default, but when `openBrowser` is called from [repl](/api/repl/) it launches the browser in headful mode.

**Connecting to a remote browser**

When `host`, `port`, or `target` is supplied, Taiko connects to an existing browser instead of launching one. Taiko uses [chrome-remote-interface](https://github.com/cyrus-and/chrome-remote-interface), which expects the remote endpoint to expose Chrome's DevTools HTTP discovery API on `host` and `port`.

The endpoint must provide:

- `GET /json/protocol` - the Chrome DevTools Protocol description. Taiko requests this before opening the WebSocket connection.
- `GET /json/list` - the list of available targets, when `target` is omitted or is a target ID.

The discovery requests use HTTP, or HTTPS when `secure` is `true`.

`target` can be a target ID or a full WebSocket debugger URL such as `wss://chrome.example.com/devtools/browser/<id>`. A WebSocket URL skips `/json/list`, but it does not remove the `/json/protocol` requirement: Taiko still needs the protocol description before it can open the WebSocket.

This means a forwarding proxy or DevTools host that exposes both `/json/*` and the WebSocket endpoint works, while a hosted browser that provides only a single authenticated WebSocket URL does not work with the default configuration because Taiko cannot fetch `/json/protocol`.

## Examples

```js
await openBrowser({headless: false})
```

```js
await openBrowser()
```

```js
await openBrowser({args:['--window-size=1440,900']})
```

```js
await openBrowser({args: [
     '--disable-gpu',
      '--disable-dev-shm-usage',
      '--disable-setuid-sandbox',
      '--no-first-run',
      '--no-sandbox',
      '--no-zygote']}) # These are recommended args that has to be passed when running in docker
```

```js
// The remote host must expose the DevTools HTTP API (`/json/protocol`) even when `target` is a WebSocket URL.
await openBrowser({host: 'chrome.example.com', port: 9222, secure: true, target: 'wss://chrome.example.com/devtools/browser/<id>'})
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `options` | [Object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object) | eg. {headless: true\|false, args:['--window-size=1440,900']} Default: `{headless:true}`. |
| `options.headless` | [boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Option to open browser in headless/headful mode. Default: `true`. |
| `options.args` | [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) | [Chromium browser launch options](https://peter.sh/experiments/chromium-command-line-switches/). Default: `[]`. |
| `options.host` | [string](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) | Remote host that exposes the Chrome DevTools HTTP discovery API. Default: `'127.0.0.1'`. |
| `options.target` | [string](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) | Target ID or WebSocket debugger URL. When omitted, Taiko uses the first page target from `GET /json/list`. A WebSocket URL still requires `GET /json/protocol` on `host` and `port`. |
| `options.port` | [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number) | Remote debugging port for the Chrome DevTools HTTP discovery API. Default: `0`. |
| `options.useHostName` | [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number) | Use the configured hostname as-is instead of resolving it to an IP address. Default: `false`. |
| `options.secure` | [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number) | Use HTTPS for discovery requests and WSS for the WebSocket connection. Default: `false`. |
| `options.ignoreCertificateErrors` | [boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Option to ignore certificate errors. Default: `true`. |
| `options.observe` | [boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Option to run each command after a delay. Useful to observe what is happening in the browser. Default: `false`. |
| `options.observeTime` | [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number) | Option to modify delay time for observe mode. Accepts value in milliseconds. Default: `3000`. |
| `options.dumpio` | [boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | Option to dump IO from browser. Default: `false`. |

## Returns

| Type | Description |
| --- | --- |
| [Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)<`void`> |  |
