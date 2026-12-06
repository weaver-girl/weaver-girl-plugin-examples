# `http-chain`

Propagates W3C traceparent across OkHttp and Apache HttpClient outbound calls.

| | |
| --- | --- |
| Registry name | `http-chain` |
| Published version | `3.0.0-rc.1` |
| Depends on | `okhttp`, `httpclient` |
| Requires | — |
| Frameworks | — |

## What is in the jar

`META-INF/weaver-girl-plugin.properties` (this table), `META-INF/weavergirl-capabilities`
(the name `enabledPlugins`/`disabledPlugins` match), and the ServiceLoader entry under
`META-INF/services/`. Those three files are what make a jar a Weaver-Girl plugin; the compiled
classes in the published jar are minimal stubs so the example stays small.

## Publishing it again

The registry verifies a jar before it stores it. Republishing this one, or your own version of it:

```bash
curl -f -X POST "$REGISTRY/api/versions" \
  -H "Authorization: Bearer $REGISTRY_TOKEN" \
  -F file=@target/weaver-girl-plugin-http-chain-3.0.0-rc.1.jar \
  -F publish=true -F allowWarnings=true
```

See [the repository README](../README.md) for where the bytes end up (one release per plugin).
