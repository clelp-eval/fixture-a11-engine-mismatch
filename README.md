# fixture-a11-engine-mismatch

`package.json` declares `"engines": { "node": ">=99.0.0" }`
and `.npmrc` sets `engine-strict=true`. No Node 99 exists, so
`npm install` aborts on the engine check.

## Install
```
npm install
```
