### Publish manifest to the local Zapp Server
> Prerequisites: Fully functional local Zapp server, including applicaster2, accounts, AIS etc.
1. Create a local access token via `accounts.test` if missing.
1. Take care! ^ make sure it is NOT the `ZAPP_TOKEN` which already exists in your env vars.
1. Start your local Zapp server, e.g. on `localhost:4000`.
1. `zappifest publish --manifest << MANIFEST_PATH >> --access-token << LOCAL_ACCESS_TOKEN >> --override-url http://localhost:4000/api/v1/admin --new`

### Update manifest in local Zapp server
> Prerequisites: Same as above
1.  `zappifest publish --plugin-id << PLUGIN_ID >> --manifest << MANIFEST_PATH >> --access-token << LOCAL_ACCESS_TOKEN >> --override-url http://localhost:4000/api/v1/admin`