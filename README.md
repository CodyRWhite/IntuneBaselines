<h1 align="center">IntuneBaselines</h1>

<p align="center">
  <a href="https://github.com/CodyRWhite/IntuneBaselines/actions/workflows/checks.yml"><img alt="Checks" src="https://github.com/CodyRWhite/IntuneBaselines/actions/workflows/checks.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/CodyRWhite/IntuneBaselines"></a>
  <img alt="Status: snapshot" src="https://img.shields.io/badge/status-snapshot-lightgrey">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-4468BB">
</p>

Setting up app deployment in Intune and don't want to start from an empty list? This repository has
37 app definitions for Windows: which apps to push, which to offer and which to remove.

## What's in It

The [Applications folder](IntuneBasline/Applications) holds one JSON file per app:

| Group | Apps | What happens |
|---|---|---|
| [Required](IntuneBasline/Applications/readme.md#required-for-all-devices) | 3 | Installed on all devices |
| [Available](IntuneBasline/Applications/readme.md#available-to-all-licensed-users) | 21 | Licensed users install them when they like |
| [Uninstall](IntuneBasline/Applications/readme.md#uninstalled-from-all-devices) | 13 | Removed from all devices |

Every app is a Microsoft Store app (new). The [app list](IntuneBasline/Applications/readme.md) has the
names and package identifiers.

Each file is an app object as Microsoft Graph returns it
([`winGetApp`](https://learn.microsoft.com/en-us/graph/api/resources/intune-apps-wingetapp?view=graph-rest-beta),
beta), with its description, links, icon, install context and assignments. The files are UTF-16
encoded.

## Status

A snapshot of app definitions, not a tool. There's no import script, and only apps are here so far, despite the wider
name. The checks make sure the JSON files still parse, not that Intune accepts them.

## What You Need

A Microsoft Intune tenant and an account that can add and assign apps.

## Using It

There's no import script here, so treat the files as your reference:

1. **Pick the app** in the [app list](IntuneBasline/Applications/readme.md).
2. **Add it in Intune** as a Microsoft Store app (new). Microsoft's guide,
   [Add Microsoft Store apps to Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/apps/store-apps-microsoft),
   shows the steps. Search by name or package identifier.
3. **Set the install context and assignment** to match the list.

## Watch Out For

- **Uninstall assignments are real.** Assigned to all devices, they remove those apps everywhere in
  scope. Read the list first and try it on a test group.
- **IDs don't carry over.** The app, assignment and group IDs in the files won't match your tenant.
- **The details are a snapshot.** Descriptions, links and identifiers date from when the
  files were saved, so check them in the Store search when you add an app.

## Contributing and Security

- **Ideas and bugs** are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) says how a change gets in.
- **Security problems** go in private: see [SECURITY.md](SECURITY.md).

## License

[GNU General Public License v3.0](LICENSE). App names, icons and descriptions in the files belong to their makers,
and the license of this repository gives you no rights to them.
