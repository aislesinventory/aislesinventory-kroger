# aisles-kroger

The official CLI and JavaScript client for [Aisles Kroger Stock](https://aislesinventory-kroger.com/): which Kroger-family stores have an everyday item in stock, with price. Read-only, no key.

```sh
npx -y aisles-kroger search "eggs" --city chicago
npx -y aisles-kroger ask "where can I buy eggs in miami"
```

```js
const { createClient } = require('aisles-kroger');
const aisles = createClient(); // https://aislesinventory-kroger.com
const r = await aisles.search({ q: 'eggs', city: 'chicago' });
```

API docs: https://aislesinventory-kroger.com/developers · OpenAPI: https://aislesinventory-kroger.com/openapi.json · MCP: https://aislesinventory-kroger.com/mcp
