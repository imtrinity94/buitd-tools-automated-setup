# Troubleshooting: gotchas and what can break

Two lists: problems I actually hit while building and testing the scripts (and how they are handled now),
and the things most likely to break on a machine that isn't mine. For first-push errors (wrong profile,
missing project, 401s) see [Getting started → First-push errors](getting-started.md#7-first-push-errors).

## Gotchas I ran into

- **Wrong extension ID.** Older guides use `vmware-pscoe.vrdev`, which the Marketplace doesn't know.
  The extension is `vmware-pscoe.vrealize-developer-tools`.
- **`install-node-deps` fails with code 1.** Maven hid the cause; with `-X` it turned out npm couldn't write to
  `~/.npm/_cacache` (`EACCES`), because an old `sudo npm` had left root-owned folders. The macOS script now
  detects this and gives Build Tools its own npm cache. The permanent fix is `sudo chown -R $(id -u):$(id -g) ~/.npm`.
- **`Port is not a number: Cannot parse null string`.** I pushed with a profile name that didn't exist. Maven only
  warns *"The requested profile could not be activated"* and carries on with no host and no port.
- **`Project id for project 'X' could not be found on target system`.** The login worked, but the project in the
  profile didn't exist in that organization. Names are case-sensitive.
- **`Auth port is not a number ... Proceeding with default value: 443`.** Shows up on every VCF Automation push.
  It's harmless.
- **Windows short paths.** On an account like `M.Goyal`, `%TEMP%` came back as an 8.3 short path
  (`C:\Users\ABC~1.XYZ\...`) and `Remove-Item` couldn't resolve it. The Windows script now downloads to
  `%USERPROFILE%\.buildtools\downloads` and uses `-LiteralPath` everywhere.
- **PowerShell 5.1 and native stderr.** With `$ErrorActionPreference = 'Stop'`, a tool that writes to stderr
  (`java -version` does) stops the script. The script runs native tools in a small wrapper that relaxes this.
  The same thing makes a normal `mvn` run in PowerShell 5.1 print a red `mvn : ... NativeCommandError` block
  when Build Tools logs to stderr. It is not an error; look for `BUILD SUCCESS` / `BUILD FAILURE`.
- **Quote `-D` options in PowerShell.** PowerShell splits `-Dvro.importOldVersions=true` at the dot. Write
  `"-Dvro.importOldVersions=true"`. `cmd.exe` doesn't need the quotes.
- **`mvn vra-ng:push` doesn't exist.** The vra-ng plugin only packages and pulls; VM Apps projects are pushed with
  `vrealize:push`, like Orchestrator projects.
- **Maven 4 plugin warnings.** *"Ignoring incompatible plugin version 4.0.0-beta-… Required Maven version 4.0.0…"*
  appears on every build with Maven 3.9.x. Maven picks the latest 3.x-compatible version; ignore it.
- **The build log shows the signing key password.** vropkg is called with `--keyPass …` and Maven prints that
  command line. Cut that line before you share a build log.
- **VS Code Orchestrator Explorer on VCF Automation 9.** It can't log in with extension 2.5.7. See
  [Getting started → Set up VS Code](getting-started.md#2-set-up-vs-code) and
  [vrealize-developer-tools#240](https://github.com/vmware/vrealize-developer-tools/issues/240).

## What can still break on someone else's machine

My Mac and my Windows laptop are not your corporate workstation. Apart from the network and permissions,
these are the things to check first if the setup fails somewhere else:

- **Another Java or Node earlier on the PATH.** On Windows the system PATH always comes before the user PATH, so a
  machine-wide Node 18 or Oracle Java wins in a new terminal. On macOS, nvm, SDKMAN or jenv in `~/.zshrc` load
  after `~/.zprofile` and take over. Run `which node` / `where node` and `node -v` before blaming Build Tools.
- **A company Maven or npm mirror.** If Maven Central and npmjs are blocked and everything goes through
  Artifactory or Nexus, you need your `<mirrors>` back in `settings.xml` and the registry in `.npmrc`.
  Build Tools runs `npm install` during the build too. The script regenerates `settings.xml` from the saved
  profiles and doesn't carry mirrors, servers or proxies over yet; your old file is backed up first.
- **TLS inspection (Zscaler and friends).** PowerShell and curl trust the OS certificate store, so the downloads
  work, but Java and Node don't. Maven fails with `PKIX path building failed` until the corporate root CA is in
  the JDK's `cacerts` (and `NODE_EXTRA_CA_CERTS` for Node). Because the scripts use a private JDK, you can import
  it without admin rights.
- **Application allow-listing.** AppLocker, WDAC or an MDM policy may block `java.exe` and `node.exe` from a user
  folder. Locked-down Windows can also run PowerShell in Constrained Language Mode, and a Group Policy of
  `AllSigned` overrides `-ExecutionPolicy Bypass`.
- **Windows path length.** `node_modules` nests deeply, and a long user name plus project path can go past
  260 characters.
- **Single sign-on accounts.** If the organization only allows SSO, there's no local password and the
  `user@org` login doesn't work. Use a local account for Build Tools.
- **Other editors.** Cursor, VSCodium and similar editors use Open VSX, where the vRealize Developer Tools
  extension may not be available.

## About the password in `settings.xml`

Build Tools reads the VCF Automation password from `settings.xml` as plain text; Maven's password encryption only
covers `<server>` entries, not profile properties. The scripts lock the file down to your user (mode 600 on macOS,
an ACL on Windows), and on Windows the copy in the saved profile file is DPAPI-encrypted. Still, use a lab or
service account, not your personal login, and keep the SSL-ignore flags for labs.
