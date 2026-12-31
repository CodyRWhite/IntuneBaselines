# Applications

37 Intune app definitions, one JSON file each. All of them are of the Microsoft Store app (new) type
(`#microsoft.graph.winGetApp`). See the [repository README](../../README.md) for how to use them.

The `z_` prefix marks the apps that are assigned for uninstall, and sorts them to the end of a list.

## Required for All Devices

| App | Package identifier | Installs as |
|---|---|---|
| Company Portal | `9WZDNCRFJ3PZ` | system |
| Microsoft Store | `9WZDNCRFJBMP` | system |
| PowerShell 7 | `9MZ1SNWT0N5D` | system |

## Available to All Licensed Users

| App | Package identifier | Installs as |
|---|---|---|
| Adobe Acrobat Reader DC | `XPDP273C0XHQH2` | system |
| Blender | `9PP3C07GTVRH` | user |
| Devolutions Remote Desktop Manager | `XPFCXHF337W98S` | system |
| Foxit PDF Reader | `XPFCG5NRKXQPKT` | system |
| HEIF Image Extensions | `9PMMSR1CGPWG` | user |
| Inkscape | `9PD9BHGLFC7H` | user |
| IrfanView64 | `9PJZ3BTL5PV6` | user |
| Keeper® Password Manager | `9N040SRQ0S8C` | user |
| Mozilla Firefox | `9NZVDKPMR9RD` | user |
| MPEG-2 Video Extension | `9N95Q1ZZPMH4` | user |
| OBS Studio | `XPFFH613W8V6LV` | system |
| PDF Document Scanner | `9NBLGGH4THTC` | user |
| Power BI Desktop | `9NTXR16HNW1T` | user |
| Raw Image Extension | `9NCTDW2W1BH8` | user |
| Snipping Tool | `9MZ95KL8MR0L` | user |
| Splashtop Business | `9NKVM63J25PB` | user |
| Termius - SSH & SFTP client | `9NK1GDVPX09V` | system |
| TreeSize Free | `XP9M26RSCLNT88` | system |
| VLC | `XPDM1ZW6815MQM` | system |
| Windows Configuration Designer | `9NBLGGH4TX22` | system |
| Yubico Authenticator | `9NFNG39387K0` | user |

## Uninstalled From All Devices

| App | Package identifier | Installs as |
|---|---|---|
| z_ Cortana | `9NFFX4SZZ23L` | system |
| z_ Feedback Hub | `9NBLGGH4R32N` | system |
| z_ Get Help | `9PKDZBMV1H3T` | system |
| z_ Mail and Calendar | `9WZDNCRFHVQM` | system |
| z_ Microsoft 365 (Office) | `9WZDNCRD29V9` | system |
| z_ Microsoft Clipchamp | `9P1J8S7CCWWT` | system |
| z_ Microsoft News | `9WZDNCRFHVFW` | system |
| z_ Microsoft Tips | `9WZDNCRDTBJJ` | system |
| z_ Movies & TV | `9WZDNCRFJ3P2` | system |
| z_ Phone Link | `9NMPJ99VJBWV` | system |
| z_ Windows Maps | `9WZDNCRDTBVB` | system |
| z_ Xbox | `9MV0B5HZVK9Z` | system |
| z_ Xbox Game Bar | `9NZKPSTSNW4P` | system |

The Clipchamp file has two more assignments: one group is excluded from the uninstall, and another
group gets the app as required. Both groups belong to the tenant the file came from, so use your own.
