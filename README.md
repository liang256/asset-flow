# asset-flow

A minimal proof of concept for previewing asset load, version update, and unload as commands, then applying those commands as a separate step.

`model.py` records current scene state and a desired version, then emits the operations that would run. `version_table.py` is UI logic: **Preview** prints that plan. In this standalone PoC, **Execute** stubs apply against an in-memory stand-in for the scene.

## Why this exists

From the artist's side, intent is small: get a specific version, remove a version, or release a new version. Syncing missing files and surfacing newer versions belong beneath that boundary. A DCC scene and the studio cloud DB are two state stores with different version roles, like an upstream package registry or GitHub repo that holds every published version versus a downstream project that pins specific ones. The asset manager's core job is per-asset version reconciliation between the cloud DB and the current scene.

This PoC came out of work on a production VFX studio Maya asset manager that loaded assets, updated them to a specific version, released them, and unloaded them. A coworker had built the original system with asset state and operations bundled inside stateful OOP classes, which made it hard to determine *what* was going to happen, and *how*, before the scene changed.

The original studio repository cannot be shown next to this demo. `AssetPackage` copies that hierarchy in simplified form: one root asset and typed children. The PoC isolates the reconciliation step: compute and preview the next operations, then execute.

## Before and after

**Coupled stateful OOP.** Each asset object owned both its current state and the methods that loaded, updated, released, or unloaded it. Previewing a change meant mentally simulating those methods and their side effects.

**Decoupled compute, then execute.** Desired versions are written onto `TrackedAsset.new_version`. `to_command()` and `generate_commands()` produce a plan from current state versus intent. Execution is a later, separate pass.

| | Coupled OOP manager | asset-flow |
|---|---|---|
| State | Mixed with load / update / release / unload methods | Scene fields (`current_version`, `hub_set_name`) stay distinct from intent (`new_version`) |
| Preview | Implicit in method side effects | `Preview` calls `generate_commands()` and prints the plan |
| Execute | The same objects mutate the scene | A separate executor applies the already computed commands |

## Data flow

1. Dropdowns in the UI call `TrackedAsset.set_version()`. That writes intent only.
2. **Preview** calls `model.generate_commands(packages)` and displays the result. `current_version` and `hub_set_name` stay unchanged.
3. **Execute** in this PoC calls the inline stub `create_updated_package()` for each package, rebuilds the table, and clears the command pane.

`model.py` only computes commands. `version_table.py` is meant to be UI logic only. In production, command execution belongs in a separate DCC-specific executor/adapter (Maya, Blender, and so on). For this standalone PoC's simplicity, execution is stubbed inline in `version_table.py` — create assigns a fake hub name such as `camera_asset_cam_v1_node` — instead of wiring a real DCC backend.

## What this decoupling unlocks

The planner emits plain data (`create`, `update`, `remove`, `still`). It does not know how or where those commands run, so execution is pluggable: a DCC executor, a subprocess, an async worker, or an event-driven orchestrator can consume the same plan. The asset model stays unaware of external tools.

In the original coupled Maya asset manager, Load mixed that decision with a separate sync-tool project. If an asset's dependencies were missing locally, the click path was roughly:

```python
if asset.dependencies.are_not_synced():
    launch_sync_tool_subprocess()
else:
    load(asset)
```

Artists then sat in a two-step loop: click Load, the sync window opened, they finished syncing by hand, then clicked Load again.

With command emission, the core stays free of Maya and of the sync tool. An outer executor can resolve dependencies, run a background or subprocess sync, wait for the completion event, then dispatch Load onto the DCC main thread. The same commands can also feed a headless batch runner.

This repository is a minimal PoC of the command-emission boundary itself. Dependency syncing and subprocess orchestration are production uses of that boundary; they are not implemented here.

## Model

### `TrackedAsset`

One asset: available versions, current scene version, hub set, and a target version.

- Unloaded: `current_version` and `hub_set_name` are both `None`.
- Loaded: both are set. Those two fields are treated as scene state.
- `set_version()` writes `new_version`. `None` means unload.

`to_command()` returns one of:

| Condition | Command |
|---|---|
| `current_version == new_version` | `still` |
| not in scene, target version set | `create {new_version}` |
| in scene, target is `None` | `remove {hub_set_name}` |
| in scene, target differs | `update {hub_set_name} from {current_version} to {new_version}` |

```python
from model import TrackedAsset

asset = TrackedAsset(
    available_versions=["v1", "v2", "v3"],
    current_version="v1",
    hub_set_name="hub_set_1",
)
asset.set_version("v2")
asset.to_command()  # 'update hub_set_1 from v1 to v2'
```

### `AssetPackage`

A `dict` of `TrackedAsset`s with a `root_asset_key`. Children are every other key. This is the simplified studio package: a root asset plus attachments such as rig and animation.

Package command rules:

- If the root command is not `still`, the package command is `[root_hub_set, root_command]`. Child operations are omitted; a root change replaces the package.
- If the root is unchanged, child operations are listed as `(asset_type, command)`.
- If nothing changed, the package command is `[]`.

```python
from model import AssetPackage, TrackedAsset

assets = {
    "root_asset": TrackedAsset(["v1", "v2"], "v1", "hub_root"),
    "child_asset": TrackedAsset(["v1", "v2"], "v1", "hub_child"),
}
package = AssetPackage("root_asset", assets)
package.child_assets["child_asset"].set_version("v2")
package.to_command()
# ['hub_root', ('child_asset', 'update hub_child from v1 to v2')]
```

`generate_commands(packages)` maps `to_command()` over a list of packages.

## Demo

The sample UI shows two camera packages. Columns are `cameraPkg` (root), `rig`, and `animation`. `None` means unloaded. The recording walks through choosing versions, previewing `create` / `remove` commands, and executing them.

![Demo](demo.gif)

On execute, a root change rebuilds that package and resets its children to unloaded, matching the package command rule above. Child-only changes apply under an unchanged root.

## Layout

| Path | Role |
|---|---|
| `model.py` | `TrackedAsset`, `AssetPackage`, `generate_commands` — compute only |
| `version_table.py` | PySide6 UI: preview, plus a PoC-only inline execute stub |
| `test_model.py` | Command generation for assets and packages |
| `test_version_table.py` | Package rebuild after a root create |
| `requirements.txt` | `PySide6==6.5.0` |
| `demo.gif` | UI recording |

## Quick start

```bash
git clone https://github.com/liang256/asset-flow.git
cd asset-flow
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python version_table.py
```

## Tests

Install pytest separately from `requirements.txt`, then run:

```bash
pip install pytest
pytest
```

`test_model.py` covers command generation. `test_version_table.py` imports `version_table`, so PySide6 must be installed for the full suite.
