# About Plugin Permissions

Plugin permissions can be managed with any permission manager, such as [LuckPerms](https://luckperms.net/).

## Available Permisisons

The table below represents all available permissions.

> [!IMPORTANT]
> All permissions are preceeded with `hatcosmetics.` but have been removed for brevity.

|      Permission       | Since   | Default | Enables                                                   |
|:---------------------:|:--------|:--------|:----------------------------------------------------------|
|       `reload`        | `1.0.0` | OP (1)  | Fully reloading the plugin, loading any new file changes. |
| `hat.<COSMETIC_NAME>` | `1.0.0` |         | Player equipping <COSMETIC_NAME>.                         |

### Table Representation

The following definitions have been used for this table:
- **Permission**: Permission name, preceded by `hatcosmetics.`.
- **Since**: Permission available from the specified plugin version.
- **Default**: By default, ALLOW (1) or DISALLOW (0) the specified player group.
- **Enables**: Enables you (the server manager) to manage (ALLOW or DISALLOW) the permission.