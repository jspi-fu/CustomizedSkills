# DSL Version Delta Log

Records the node types and fields added in each Dify DSL version. Use it with `config.yml` to avoid emitting nodes or fields that the target instance cannot import.

## Usage

1. Read `dsl_version` from `references/config.yml`.
2. Use only nodes and fields available in that version or earlier.
3. When `reference_dsl` is set, prefer the structure of that exported file; this log only fills gaps.
4. The Dify version ranges below are checked against `CURRENT_DSL_VERSION` in `api/services/app_dsl_service.py` of the listed releases, up to Dify v1.13.0 (DSL 0.6.0).

## Version Map

| DSL version | Dify versions | Additions |
|---|---|---|
| `0.6.0` | v1.13.0+ | `human-input` node. |
| `0.5.0` | v1.10.0 ~ v1.12.x | `datasource`, `datasource-empty`, `knowledge-index`, `trigger-schedule`, `trigger-webhook`, `trigger-plugin` nodes. |
| `0.4.0` | v1.8.0 ~ v1.9.x | No new node types. Iteration `is_parallel` / `parallel_nums`; LLM `structured_output` (v1.8.0+) and `reasoning_format` (v1.9.0+). |
| `0.3.x` | v1.4.0 ~ v1.7.x | No new node types in `BlockEnum`; field-level changes are not enumerated here. |
| `0.2.0` | v1.3.0 | `loop`, `loop-start`, `loop-end` nodes. |
| `0.1.5` | v0.14.2 ~ v1.2.x | `agent` node appears from v1.0.0; exports from v1.0.0 also include top-level `dependencies`. |
| `0.1.4` | v0.13.0 | `iteration`, `iteration-start`, `document-extractor`, `list-operator`, `variable-aggregator`, `assigner` available. |
| `0.1.0 ~ 0.1.3` | v0.6.x ~ v0.12.x | Initial DSL line; base workflow nodes only. Exact node set varies by release. |

## Dependencies

- Dify v1.0.0+ exports top-level `dependencies` even though the DSL version is still `0.1.5`.
- On import, Dify derives dependencies from the graph when the file is `0.1.5` or older and has no `dependencies`.
- For `0.2.0+`, emit `dependencies: []` or the real plugin list explicitly.

## Notes

- `sys.query` is available only in `advanced-chat`; `workflow` mode must read Start variables instead.
- `memory` is valid only on LLM nodes in `advanced-chat`.
- A feature can exist before the version that officially documents it. If the target instance rejects a field, re-export a minimal app from that instance and use it as `reference_dsl`.
