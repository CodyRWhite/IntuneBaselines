# IntuneBaselines

Setting up app deployment in Intune and don't want to start from an empty list? This repository has
37 app definitions for Windows: which apps to push, which to offer and which to remove.

## What's in It

The [Applications folder](IntuneBasline/Applications) holds one JSON file per app:

- **3 required** apps for all devices.
- **21 available** apps that licensed users can install themselves.
- **13 uninstalls** for all devices.

Every app is a Microsoft Store app (new). The [app list](IntuneBasline/Applications/readme.md) has the
names and package identifiers.

Each file is an app object as Microsoft Graph returns it
([`winGetApp`](https://learn.microsoft.com/en-us/graph/api/resources/intune-apps-wingetapp?view=graph-rest-beta),
beta), with its description, links, icon, install context and assignments. The files are UTF-16
encoded.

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
- **IDs don't carry over.** App, assignment and group IDs in the files belong to the tenant they came
  from.
- **The details are a snapshot.** Descriptions, links and identifiers date from when the
  files were saved, so check them in the Store search when you add an app.

## License

[GNU General Public License v3.0](LICENSE).
