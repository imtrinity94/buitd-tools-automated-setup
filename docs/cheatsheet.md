# Cheat sheet: project types, push / pull, useful options

Replace `lab-vcfa` with your own profile id (`doctor` lists them). In PowerShell, quote `-P` / `-D` options that
contain a dot, e.g. `"-Dvro.importOldVersions=true"`. More detail per type: [Getting started](getting-started.md#4-project-types).

## Project types (`-ProjectType` / `PTYPE=`)

| Type | What you write | Pull back? |
|---|---|---|
| `js` | Actions in plain ES5 JavaScript, with Jasmine tests | Yes, `vro:pull` |
| `xml` | Workflows, configuration and resource elements as exported from Orchestrator | Yes, `vro:pull` (the vRO package decides what) |
| `mixed` | An actions module and a workflows module | Yes, per module with `-pl` |
| `ts` | TypeScript actions, workflows, configurations and policies, compiled to ES5 | No, Git is the source of truth |
| `vra` | VM Apps / Aria Automation 8 content: cloud templates, catalog items, policies, subscriptions | Yes, `vra-ng:pull` |

```powershell
# Windows: -ProjectType js | xml | mixed | ts | vra
.\bt-setup.ps1 new-project -Cust LAB -Scope demo -ProjectType ts -MavenProfile lab-vcfa
```
```bash
# macOS: PTYPE=js | xml | mixed | ts | vra
CUST=LAB SCOPE=demo PTYPE=ts PROFILE=lab-vcfa ./bt-setup.sh new-project
```
Leave any of them out and the script asks for it (the type defaults to `mixed`).

## Build, push and pull (in the project folder)

| Command | What it does |
|---|---|
| `mvn clean package` | Builds, runs the tests and makes the signed package. No server involved. |
| `mvn clean package vrealize:push -Plab-vcfa` | Builds and pushes to the target in the profile. The same goal for every type, `vra` included. |
| `mvn package vrealize:push -Plab-vcfa -DskipTests -o` | Faster re-push while iterating. Go back to `clean` after renaming or deleting files. |
| `mvn vro:pull -Plab-vcfa` | Pulls Orchestrator content back into `src`, overwriting local files. Commit first. |
| `mvn vro:pull -Plab-vcfa -pl workflows` | Pulls one module of a `mixed` project |
| `mvn vra-ng:pull -Plab-vcfa` | Pulls VM Apps content; the project-level `content.yaml` decides what |

## Useful options

| Option | When to use it |
|---|---|
| `-DincludeDependencies=false` | Stop re-pushing the `com.vmware.pscoe.library.*` packages once they are on the server |
| `-Dvro.importOldVersions=true` | Push a version older than the one on the server |
| `-Dvro.packageExportConfigurationAttributeValues=true` | On `vro:pull`: also bring back configuration element values |
| `-Dvrang.data.collection.delay.seconds=600` | On a `vra` push: give VCF Automation time to collect new vRO workflows that templates use |
| `-DskipTests` | Skip the unit tests |
| `-o` | Offline: no Maven checks for plugin and dependency updates (the push still reaches the server) |
| `-e` / `-X` | Stack trace / full debug output when something fails |
