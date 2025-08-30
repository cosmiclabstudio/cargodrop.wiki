# What is this?
A type of file for CargoDrop to know what to work with your game resource directory. This file is provided by the `--resources` arguments along with your file name in the command line.

This file is usually downloaded from the remote `update_server` from the config. Bundling this file with your resources will not do anything.

Please use `--generate-metadata` argument to generate this file.

# File structure
```json
{
  "name": "My Minecraft Modpack",
  "version": "1.4.25",
  "resource_set_hash": "911a9588d2f32df87bd2af01231f6f34092eb18a",
  "patches": [],
  "resources": [
    {
      "path": "mods/dummmmmmy-1.20-2.0.9.jar",
      "hash": "782d16edca6fa22fb72fa825cec39117bbb7e78a",
      "size": 363044,
      "url": "https://cdn.modrinth.com/data/Adega8YN/versions/zAahRq2q/dummmmmmy-1.20-2.0.9.jar"
    },
    {
      "path": "mods/dynamic-fps-3.9.5+minecraft-1.20.0-forge.jar",
      "hash": "a034d1752abd84dc188852dac1ef87fb8ab2247a",
      "size": 376061,
      "url": "https://cdn.modrinth.com/data/LQ3K71Q1/versions/JsDP4XZK/dynamic-fps-3.9.5%2Bminecraft-1.20.0-forge.jar"
    }
  ]
}
```
- `name`: The name of your resources.
- `version`: The version of your resources. This get incremented every time metadata generation is run.
- `resource_set_hash`: The SHA1 hash that get generated for all of the resources list.
- `patches`: List of files that will get deleted automatically. Will ignore any `preserve` entries in the Configuration.
- `resources`: List of resources file to be downloaded.
    - `path`: The relative path to the resources
    - `hash`: SHA1 hash of the file.
    - `size`: The total file size for progress bar.
    - `url`: Direct URL to download the resources. (Read more below)

# Supported URL types
Only direct URLs to file is supported. If the URL leads to an redirect or a page, it will fail.

That means most of the time, CDN links will be the most suitable.

If this is not possible, you can upload the file to your preferred provider and grab its direct URL from here.

# Missing download URL
Upon generating resources with provider enabled such as Modrinth, if the provider unable to find an suitable URL, the direct URL will be left blank. All of these blank URLs will be sorted to the bottom of the list for you to easily fill in the rest.


