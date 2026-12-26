# payload source dossier

[Source revision](https://github.com/jumpstartscaling/payload/commit/ec6bba5b7924abc6a1beee55389afc78764bb69d) · GitHub ID 1133767129

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 7,724 tracked paths at the checked commit. It contains 275 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Count documents matching a collection query](https://github.com/jumpstartscaling/payload/blob/ec6bba5b7924abc6a1beee55389afc78764bb69d/packages/sdk/src/index.ts#L156-L156) — Delegate a typed collection count request to the SDK helper and return the number of matching documents.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Count documents matching a collection query](https://github.com/jumpstartscaling/payload/tree/ec6bba5b7924abc6a1beee55389afc78764bb69d/packages/sdk/src) · [line 156](https://github.com/jumpstartscaling/payload/blob/ec6bba5b7924abc6a1beee55389afc78764bb69d/packages/sdk/src/index.ts#L156-L156)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `0b2f33e4b915c6ef001dc3387fe93b838ba8922c` and the count with 7,724 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse ec6bba5b7924abc6a1beee55389afc78764bb69d^{tree}
# Count tracked entries
git ls-tree -r -z --name-only ec6bba5b7924abc6a1beee55389afc78764bb69d | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read count documents matching a collection query
git show ec6bba5b7924abc6a1beee55389afc78764bb69d:packages/sdk/src/index.ts | nl -ba | sed -n '154,158p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
