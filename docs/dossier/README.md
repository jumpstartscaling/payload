# payload source dossier

[Source revision](https://github.com/jumpstartscaling/payload/commit/ec6bba5b7924abc6a1beee55389afc78764bb69d) · GitHub ID 1133767129

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 7,724 tracked paths at the checked commit. It contains 275 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Count documents matching a collection query](https://github.com/jumpstartscaling/payload/blob/ec6bba5b7924abc6a1beee55389afc78764bb69d/packages/sdk/src/index.ts#L156-L156) — Delegate a typed collection count request to the SDK helper and return the number of matching documents.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
