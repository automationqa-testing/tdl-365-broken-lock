# tdl-365-broken-lock

QA fixture for TDL-365. **The package install fails on purpose.**

Copied from branch `ts-vitest1-npm` of `automationqa-testing/wb-micro-fixtures`.

## The one change

`package.json` declares `left-pad` 1.3.0, but `package-lock.json` does not contain it.
`npm ci` stops with `EUSAGE` and installs nothing.

Do not run `npm install` and commit the result: that repairs the lock file and the fixture stops working.

## Expected in a scan

`ts-eslint-sonarjs` and `ts-eslint-security`:

- failed with "package install failed": pass
- skipped with `parser_config_unavailable`: fail
