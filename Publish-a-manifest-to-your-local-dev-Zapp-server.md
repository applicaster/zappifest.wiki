### Publish manifest to the local Zapp Server
> Prerequisites: Fully functional local Zapp server, including applicaster2, accounts, AIS etc.
1. Create a local access token via `accounts.test` if missing.
1. Add the matching "per account roles" in `accounts.test`
1. Take care! ^ make sure it is NOT the `ZAPP_TOKEN` which already exists in your env vars.
1. Start your local Zapp server, e.g. on `localhost:4000` via `yarn hot-rails`

#### Totally brand new plugin
1. `ruby lib/zappifest publish --manifest << MANIFEST_PATH >> --access-token << LOCAL_ACCESS_TOKEN >> --base-url http://localhost:4000/api/v1/admin --accounts-url http://accounts.test/api/v1 --trace --account << Account owner of the specific plugin >> --new`

#### New plugin version of existing plugin
1. `ruby lib/zappifest.rb publish --manifest << MANIFEST_PATH >> --access-token << LOCAL_ACCESS_TOKEN >> --base-url http://localhost:4000/api/v1/admin --accounts-url http://accounts.test/api/v1 --trace --account << Account owner of the specific plugin >>`

### Overwrite existing plugin version of a plugin
1.  `ruby lib/zappifest.rb publish --plugin-id << PLUGIN_ID >> --manifest << MANIFEST_PATH >> --access-token << LOCAL_ACCESS_TOKEN >> --base-url http://localhost:4000/api/v1/admin --accounts-url http://accounts.test/api/v1 --trace --account << Account owner of the specific plugin >>`