# `slow-query-alert`

Raises an alert when a JDBC statement exceeds the configured threshold.

| | |
| --- | --- |
| Registry name | `slow-query-alert` |
| Published version | `1.2.1` |
| Depends on | `jdbc` |
| Requires | — |
| Frameworks | spring-boot |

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
  -F file=@target/weaver-girl-plugin-slow-query-alert-1.2.1.jar \
  -F publish=true -F allowWarnings=true
```

See [the repository README](../README.md) for where the bytes end up (one release per plugin).
