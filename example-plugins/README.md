# Example plugins: source of the published jars

The jar assets under `releases/tag/wgr-<plugin>` are built from the directories here. Each has the
contract files a Weaver-Girl plugin needs — `META-INF/weaver-girl-plugin.properties`,
`META-INF/weavergirl-capabilities`, and a `META-INF/services/` entry — plus a README that states
what the plugin does, which registry versions depend on it, and how to publish it again.

These are deliberately minimal: the point is that every release in this repository was verified by
the registry before it was stored, not that these are production plugins. Copy a directory, rename
the plugin, and you have the shape of a real plugin to work from.

| Plugin | Version | Source |
| --- | --- | --- |
| `payment-audit` | `1.0.0` | [`example-plugins/payment-audit/`](payment-audit/) |
| `order-trace` | `2.3.0` | [`example-plugins/order-trace/`](order-trace/) |
| `tenant-guard` | `0.4.1-beta.2` | [`example-plugins/tenant-guard/`](tenant-guard/) |
| `slow-query-alert` | `1.2.1` | [`example-plugins/slow-query-alert/`](slow-query-alert/) |
| `http-chain` | `3.0.0-rc.1` | [`example-plugins/http-chain/`](http-chain/) |
