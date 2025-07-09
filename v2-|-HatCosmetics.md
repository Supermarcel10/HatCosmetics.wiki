If you are looking for HatCosmetics V3 wiki, you can access it [here](v3-%7C-HatCosmetics).


## Permissions

To find out how to set up permissions, head over to the [wiki page](Permissions).



-------



## Adding Custom Cosmetics

> [!NOTE]
> This guide is written so that even those who've never edited a resource pack before can follow along.

For this guide you'll need:
- A model editor, [Blockbench](https://www.blockbench.net/) is the recommended tool.
- A text editor capable of editing `.json` files.

### Understanding Texture Packs

Cosmetics need both a `.json` model file and a `.png` texture file.
In addition to that, you'll need to edit a model replacement file.
All of these are located within a resource pack.


### Modelling Custom Cosmetics

To model and texture your own cosmetics you will need a model editor.
The recommended option is [Blockbench](https://www.blockbench.net/).
Tools such as Blender will work and will be _significantly_ harder.

# TODO



-------



# Adding Resourcepack to Server

There are a few ways to make your resourcepack accessible to others:
- [**SimpleResourcepack Plugin**](v2-|-HatCosmetics#simpleresourcepack-plugin-recommended): Semi-automated way to update your resourcepack, but requires an additional port on your container.
- [**Cloud Service Providers**](v2-|-HatCosmetics#cloud-service-provider): CSPs like Google Drive can hold and distribute your resourcepack.
- [**Manual Distribution**](v2-|-HatCosmetics#manual-distribution): For small or non-public servers you can manually send out the resource pack to your friends.


## [SimpleResourcepack Plugin](https://www.spigotmc.org/resources/simple-resourcepack.113476/) (RECOMMENDED)

SimpleResourcepack is a plugin that allows self-hosting resourcepack(s) on the same container/machine as your server.
This requires an additional port!

1. Compress the resourcepack to a `.zip` archive.
2. Configure and add resourcepack according to the [SimpleResourcepack wiki](https://github.com/TygodeVries/SimpleResourcepack/wiki).

> [!NOTE]
> HatCosmetics is looking to improve in v3 by optinally integrating with SRP and automatically updating the resourcepack for you.
> Keep an eye out for future updates and announcements!


## Cloud Service Provider

One easy way to share your resourcepack is via cloud service providers.

Some examples of cloud service providers include:
- Google Drive
- OneDrive
- GitHub / GitHub LFS

Any publicly accessible provider will work granted that the file can be publicly accessed.

> [!NOTE]
> It is not possible, nor ever will be to encrypt or obfuscate a resourcepack.\
> Each client downloads the resourcepack locally, meaning they will have access to it regardless.

In order to set this up:
1. Compress the resourcepack to a `.zip` archive.
2. Upload the `.zip` archive to your provider.
3. Copy the raw URL to directly download your file.
4. Navigate to the `server.properties` configuration of your Minecraft server, and set the `resource-pack=` value to the URL.


## Manual Distribution

It may be possible that you do not want your resourcepack public, such as for small friend servers.
In such cases, you can manually give the resourcepacks to the players, and this will also work.



-------



## Registering Cosmetics (`config.yml`)

### Getting Started

> [!IMPORTANT]
> Ensure you have started the server at least once, and have a `config.yml` file.

### Hat Properties

|   Property    | Optional? |                                     Type                                      | Description                                  |
|:-------------:|:---------:|:-----------------------------------------------------------------------------:|:---------------------------------------------|
|    `item`     |     ✅     | [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) | Override for default item used as base item. |
|    `data`     |     ✅     |                                    Integer                                    | Model Data number defined in resource pack.  |
|    `name`     |           |                                    String                                     | Name displayed on the item.                  |
| `description` |     ✅     |                                List of String                                 | Lines of text displayed underneath item.     |


### Example Hat Configuration (Default)

The default `config.yml` file should look something like:
```yml
# HatCosmetics config version: 4
# For both my sake and yours, please DO NOT change the config version!

# Refer to Spigot-API Materials for list of items: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
# Item used for all hats:
item: FEATHER
# Item used to border the hats in the GUI:
border: LIGHT_BLUE_STAINED_GLASS_PANE

# The number of hat rows in the GUI (must be between 1 and 4, or -1 for auto)
# This is only for the actual hats and not the two rows for the border and close menu item
gui_rows: 1
hide_hats: false # If set to true, players will only see hats they have access to in the GUI and equip command

hats:
  # This is where you add your hats
  staffHat:             # The name used for /hats equip and the hat's permission
    #item: DIAMOND_HOE  # (OPTIONAL) Only use if your hat uses a different item from the rest
    data: 1000101       # The custom model data defined in your resource pack for the item
    name: "&fStaff Hat" # The name displayed on the item
    #description:       # (OPTIONAL) Adds list of text underneath the "Hat Cosmetic" line
    #  - ""
    #  - "&bShow who's boss!"
```

> [!NOTE]
> The definition order of hats is the order of display in the in-game menu.


### Adding Vanilla Items

For vanilla blocks/items, you'll need an `item` line.
You can add anything as a hat, all you need is the [Spigot Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

If you have tooltips enabled (F3 + H), the ID will be shown in gray when you hover over the item on your inventory.
A Material is equivalent to the ID with the minecraft prefix removed.

While normal square blocks are just placed on the player's head, some blocks will have special position and will sit differently.
Below is an example using Big Dripleaf:

```yml
dripleaf:
  item: BIG_DRIPLEAF
  name: "Dripleaf"
```


### Adding Custom Models

> [!WARNING]
> If you don't have a resource pack with custom model hats properly set up, this will not work.

For custom models, you'll need a `data` line.
The data line should be set to the model data found in the resource pack model `.json`.
On the [example resource pack](https://github.com/Supermarcel10/HatCosmetics/blob/42b289e6d0ba1abefb380ae7beaeb5a446be9950/assets/v2/ExampleResourcepack/assets/minecraft/models/item/feather.json#L15) `feather.json`, this would be the `custom_model_data`.

```yml
customHat:
  data: 1000101
  name: "Custom Hat"
```

> [!CAUTION]
> Ensure that this data value is unique across ALL of your resource packs, including minecraft default.\
> Values over `1000000` are generally considered unique.


### Text Formatting

The hat's `name` and `description` can have custom text formats.
To view formatting options see [the Minecraft wiki](https://minecraft.wiki/w/Formatting_codes#Sample_text).

> [!NOTE]
> The example `config.yml` uses `&f` instead of `§f`.\
> Uppercase letters and both formats are accepted.