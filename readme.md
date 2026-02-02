This example is based on the [express-react example](https://github.com/vikejs/vike-photon/tree/main/examples/express-react) of the `vike-photon` repository representing a minimal Vike project with `clientRouting: false` set in [+config.ts](pages/+config.ts).

Please install the deps and start the server with

```bash
npm install
npm run dev
```

Then open http://localhost:3000/ in your browser.

You will see the following warning (or similar) logged in the browser console on every page render, although there is no explicit import from `vike/client/router` anywhere in the code:
```
installHook.js:1 Error: [vike][Warning] You shouldn't `import { something } from 'vike/client/router'` when using Server Routing. The 'vike/client/router' utilities work only with Client Routing. In particular, don't `import { navigate }` nor `import { prefetch }` as they unnecessarily bloat your client-side bundle sizes.
    at createErrorWithCleanStackTrace (vike-react___internal_integration_onRenderClient.js?v=f7061561:20395:15)
    at createError (vike-react___internal_integration_onRenderClient.js?v=f7061561:20559:15)
    at assertWarning2 (vike-react___internal_integration_onRenderClient.js?v=f7061561:20500:17)
    at assertNoContradiction (vike-react___internal_integration_onRenderClient.js?v=f7061561:23514:3)
    at assertClientRouting (vike-react___internal_integration_onRenderClient.js?v=f7061561:23506:3)
    at vike-react___internal_integration_onRenderClient.js?v=f7061561:24194:3
```
