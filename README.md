# sf6-punish-coach-widget-data

Static JSON endpoint for the **SF6 Punish Coach** Even Hub G2 app's Dashboard Widget.

The Widget's `data.endpoint` (per the Even Hub Widget spec) must be a reachable public HTTPS
URL returning a 2xx JSON response, even though the widget's actual displayed content (your
favorite moves) comes from the Plugin's on-device local storage via `config.*` bindings in
`widget/manifest.json`. This repo exists only to satisfy that reachability requirement —
`data.json`'s content is intentionally empty (`{}`) and is not otherwise used.
