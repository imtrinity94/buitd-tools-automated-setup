# Build Tools for VMware Aria – automated setup

![Automated Build Tools setup for macOS & Windows](.github/social-preview.png)

Scripts that set up a workstation for [Build Tools for VMware Aria](https://github.com/vmware/build-tools-for-vmware-aria)
and push vRO (JavaScript / TypeScript) and VCF Automation VM Apps projects.

| Folder | Platform |
|---|---|
| [`mac/`](mac/) | macOS – install, connection profiles, project scaffolding, self-test, full usage guide |
| [`windows/`](windows/) | Windows 10/11 – PowerShell 5.1+, no admin rights, same commands |

## Quick start

| | macOS | Windows |
|---|---|---|
| Install everything | `./bt-setup.sh install` | `powershell -ExecutionPolicy Bypass -File .\bt-setup.ps1 install` |
| Add a VCF Automation / vRA target | `./bt-setup.sh add-profile` | `.\bt-setup.ps1 add-profile` |
| Create a project | `./bt-setup.sh new-project` | `.\bt-setup.ps1 new-project` |
| First build (IntelliSense needs it; `new-project` runs it for js / ts / mixed) | `mvn clean package` | same |
| Check everything | `./bt-setup.sh doctor` | `.\bt-setup.ps1 doctor` |
| Push (in the project folder) | `mvn clean package vrealize:push -P<profile>` | same |
| Remove it all again | `./bt-setup.sh uninstall` | `.\bt-setup.ps1 uninstall` |

`uninstall` lists everything it will remove and asks first (add `--dry-run` / `-DryRun` to only look).
It backs up your signing certificate and profiles, puts back the `settings.xml` you had before, and
never touches your projects. JDK, Node, Git and VS Code are kept unless the script installed them
**and** you add `--remove-shared` / `-RemoveShared`. See [CHANGELOG](CHANGELOG.md) for what changed.

**Known limitation (VCF Automation 9):** the VS Code extension's Orchestrator Explorer can't log in to
VCF Automation 9 (extension 2.5.7 only has the Aria Automation 8 logins). Pushing and pulling with `mvn`
works. Details in [Getting started](docs/getting-started.md#2-set-up-vs-code); tracked in
[vrealize-developer-tools#240](https://github.com/vmware/vrealize-developer-tools/issues/240).

**Next: [Getting started](docs/getting-started.md)** – setting up VS Code, pushing your first project, what each
project type (JS, XML, mixed, TypeScript, VM Apps) gives you, and where to find the pushed content in
Orchestrator and VCF Automation. Commands at a glance: [Cheat sheet](docs/cheatsheet.md). Something broke? See [Troubleshooting](docs/troubleshooting.md).

Built on [Build Tools for VMware Aria](https://github.com/vmware/build-tools-for-vmware-aria) and the
[vRealize Developer Tools](https://github.com/vmware/vrealize-developer-tools) VS Code extension.
