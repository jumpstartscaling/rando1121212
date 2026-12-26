# rando1121212 source dossier

[Source revision](https://github.com/jumpstartscaling/rando1121212/commit/df14ce4d7703291cf21722a48b005410021d2a4b) · GitHub ID 1113364858

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 2 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

A ZIP and package lock are tracked. Confirm the upstream extension sources and version before attempting code retrieval.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The [source tree](https://github.com/jumpstartscaling/rando1121212/tree/df14ce4d7703291cf21722a48b005410021d2a4b) supports an inventory check only. No operation or exact line is asserted.

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `9e91067fff5595d4f2da771359f57b268d3a3963` and the count with 2 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse df14ce4d7703291cf21722a48b005410021d2a4b^{tree}
# Count tracked entries
git ls-tree -r -z --name-only df14ce4d7703291cf21722a48b005410021d2a4b | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
