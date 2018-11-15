### Publish manifest to the local Zapp Server
> Prerequisites: Fully functional local Zapp server, including applicaster2, accounts, AIS etc.
1. Create a local access token via `accounts.test` if missing.
1. Take care! ^ make sure it is NOT the `ZAPP_TOKEN` which already exists in your env vars.
1. Start your local Zapp server, e.g. on `localhost:4000`.
1. `zappifest publish --manifest << your_plugin_manifest.json >> --access-token << local access token >> --override-url http://localhost:4000/api/v1/admin --new`
