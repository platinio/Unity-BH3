# Installation

What BH3 needs, how to get it into a project, and how to check it works. Ten minutes.

---

## Requirements

| Requirement | Notes |
|---|---|
| **Unity 6** | BH3 is built on `6000.4.x` and also verified on `6000.6.x`. |
| **Visual Scripting** package (`com.unity.visualscripting`) | BH3 is built on it: ports, the graph canvas and Functions all come from it. `1.9.11` is the verified version. |
| *Optional:* **Pipeline** package (`com.unity.pipeline`, `0.8.0-exp.1`) | Only for the `bt_*` and `fn_*` command-line tools. They live in their own editor assembly that compiles only when the package is present; nothing else in BH3 uses it. |

---

## Install

BH3 ships as a single `.unitypackage` on its GitHub release page. The package is self-contained: the three
ArcaneOnyx modules BH3 is built on are bundled inside it, so there is nothing else to fetch.

1. Add Visual Scripting through **Window → Package Manager** or directly in `Packages/manifest.json`:

   ```json
   "com.unity.visualscripting": "1.9.11"
   ```

   Add `"com.unity.pipeline": "0.4.0-exp.1"` beside it only if you want the
   [command-line tools](../4-extending-with-csharp/05-command-line-tools.md).

2. Download `BH3.unitypackage` from the latest release.

   ```
   https://github.com/platinio/Unity-BH3/releases/latest/download/BH3.unitypackage
   ```

   A specific version is on its release page under
   [platinio/Unity-BH3/releases](https://github.com/platinio/Unity-BH3/releases).

3. Import it with **Assets → Import Package → Custom Package…**, keeping everything selected. It lands as:

   ```
   Assets/ArcaneOnyx/BH3/                   ← the tool
     Dependencies/GraphCore/                ← the graph window, canvas, port system and Blackboard panel
     Dependencies/VisualScriptingExtension/ ← Functions: named, reusable Visual Scripting graphs with a contract
   ```  

4. Let Unity compile. BH3 registers a `MODULE_BH3_EXIST` scripting define on first load so other modules can
   detect it; expect one extra recompile.

The same release page carries `BH3.Samples.unitypackage`, four small games built on BH3. It is optional:
import it after BH3 into a project that uses the Universal Render Pipeline, with `com.unity.inputsystem` and
`com.unity.ai.navigation` installed, and it lands
under `BH3/Samples/` with a README that says where to start.

Upgrading is the same import over the existing folders. Unity matches assets by GUID, so a project that
installed `1.0.3` or earlier keeps GraphCore, VisualScriptingExtension and BlockVariables in
`Assets/ArcaneOnyx/Modules/`, where those releases put them; only a fresh install uses `BH3/Dependencies/`. BH3 no
longer needs BlockVariables: an import never deletes a folder, so remove it once nothing of the project's own uses it. Each release is verified before it is published: the
package is imported into an empty Unity project, compiled, its tests run, and a player built from it.

---

## Initialise Visual Scripting

BH3's nodes and its **Set BT Variable** / **Get BT Variable** units only appear once Visual Scripting has
built its node library. One menu item does all of it:

**Tools → BH3 → Install**

![Install](../images/bh3-install.png)

It initialises Visual Scripting if the project has never used it, adds BH3's assemblies and types to the
node library and type options (keeping whatever the project already had), regenerates the nodes, and
generates the custom inspector properties. A dialog lists what it did. Running it again is harmless.

The same thing by hand, if you prefer to see each step:

1. **Edit → Project Settings → Visual Scripting**
2. Click **Initialize Visual Scripting** (only offered on a project that has never used it)
3. Under **Node Library**, add `ArcaneOnyx.BehaviorTree` and `ArcaneOnyx.GraphCore`; under **Type
   Options**, add `GuardTrigger`
4. Under **Node Library**, click **Regenerate Nodes** and wait
5. Under **Custom Inspector Properties**, click **Generate** and wait

Run **Install** (or step 4) again whenever a custom Visual Scripting **unit** does not show up in a script
graph's finder. Behavior tree nodes are different: a C# node appears in the canvas right-click menu as soon
as it compiles.

---

## Check it works

- Right-click in the Project window. **Create → Visual Scripting → Behavior Tree** should be there.
- Add a component to any GameObject: **Behavior Tree Machine** should be offered.
- Create a tree, open it, and add a node from the canvas right-click menu. The canvas should draw it.

If the create menu is missing, Visual Scripting has not been initialised. If the nodes exist but the
**Set BT Variable** unit cannot be found in a script graph, run **Tools → BH3 → Install** again.

---

## Enter Play Mode Options

BH3 works with **Project Settings → Editor → Enter Play Mode Settings** set to skip the domain reload,
which Unity is making the default for new projects. Nothing needs configuring. What that means for the state BH3 keeps
between play sessions:

- **Reset every time you press Play:** the registry of running graph instances, the flight recorders, and
  breakpoint hit counts and the agent filter.
- **Reset on entering and leaving play mode:** what the debugger is looking at (scrub position, selected
  recording, debug target) and the canvas's cached guard, sibling and node-problem lookups.
- **Kept on purpose:** armed breakpoints, the **Rec** and tracing switches, the graph clipboard and open graph
  windows. These are editor choices, not play-session state.

If you write your own nodes, the same rule applies to them as to any script: a `static` field keeps its value
across play sessions, so reset it from a `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]`
method. Per-agent state belongs in node fields, which are created fresh for every machine.

---

## Player builds

Everything in BH3 runs in a build. The debugging *recorder* is compiled out of ordinary builds and comes back
in a development build when you add the `BH3_DEV_TOOLS` scripting define. See
[Debugging: overview](../3-debugging/01-overview.md).

---

## Next

- [Your first tree](02-your-first-tree.md)
- [Core concepts](03-core-concepts.md)
