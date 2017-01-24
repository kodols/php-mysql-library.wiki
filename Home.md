# Summary

The main job of this method is to link the configuration object with the server object. As the project may have multiple connections each connection should have its own server object.

# Method Reference

### newConfiguration(void)

Returns a new `\Kodols\MySQL\Configuration` object.

### attachConfiguration($object, $id, $overwrite)

> `$object` contains the `\Kodols\MySQL\Configuration` object
>
> `$id` is an optional string variable that identifies the attached configuration with an id, if not provided the default value for this variable will be "default"
>
> `$overwrite` is an optional boolean variable with the default value of `FALSE`, this variable allows you to overwrite a previously attached configuration with a new one that matches the same `$id`.

Registers connection configuration object under a specific `$id` so it can be connected to later on.

### connect($connection_id)

> `$connection_id` is an optional string variable, if not provided it will default to "default" value.

Returns `\Kodols\MySQL\Server` object with the selected configuration determined by `$connection_id`