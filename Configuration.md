Some configuration settings are in the database and some are in a local JSON file. Orthogonally, some are public (visible to the web client) and some are private (visible only to the server).

# PublicInstanceSetting

A public instance setting is stored in a local JSON file. It can be private or public. The `--settings` command line flag specifies the filename, which defaults to `settings.json`. The JSON file has this structure:

```json
{
    "particularSetting": "value",
    "public": {
        "particularSetting": "value"
    },
    "private": {
        "particularSetting": "value"
    }
}
```

A setting can be in the root of the object, or nested in the `public` or `private` object.

* If code is running on the server:
  * If the value of the setting is an object, then the final value of the setting is the union of the public value, private value, root value, and default value (from most to least preferred for individual sub-keys).
  * If the value of the setting is not an object, then the final value of the setting is the first defined value in the root, private, public, and default.
  * Note that these are opposite preferences!
* If the code is running on the client:
  * The value for the preference is the first defined value in the public and default.
  * Note that there's no merging of objects.

