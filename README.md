# Port Congestion Advisory (peer network)

A tiny peer network for the Ghost Containers Desk. One instructions-only agent, `congestion_advisor`, answers questions about berth waits, customs inspection rates and storm notes for seven fictional ports. All data is fictional. It calls no other site and shares no actions.

Network URL (served from a second origin, the jsDelivr CDN): https://cdn.jsdelivr.net/gh/lottolove5131-lang/gd-peer@main/port_congestion

Files: `agent-manifest.json`, `port_congestion.network.json` (built from `port_congestion.hocon`), `links.json`. The caller's runtime fetches the manifest, resolves the network and runs it in the visitor's own browser on the visitor's own model and key.
