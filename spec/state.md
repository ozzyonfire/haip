# State and surfaces — draft

Surfaces are persistent named semantic trees. Application state is separate from presentation. Servers own authoritative projections; clients subscribe to authorized streams.

Snapshots contain stream ID, revision and full document. Patches carry baseRevision and revision with proposed RFC 6902 JSON Patch operations. Apply atomically only when the base matches; otherwise resynchronize. Revisions are monotonic per stream. Cross-stream atomicity is deferred.

Bindings use proposed JSON Pointer paths. Changes propagate to all subscribed clients without inference. Reconnect restores latest state. Cached offline state must be identified as stale; offline mutations are deferred.

Home Assistant remains authoritative for devices. Runtime persists surfaces and reconciles device projections after restart. Pi Durable document formats remain internal to the adapter.
