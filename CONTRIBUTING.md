# Contributing

## Development

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local mock of the Edge Add-ons API. `EDGE_API_BASE` points the action at that mock, and it refuses the setting unless it is a loopback `http` address. `EDGE_POLL_INTERVAL_MS` shortens the 10-second wait between checks for the tests, and works only together with `EDGE_API_BASE`.
