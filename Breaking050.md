# Breaking changes for 0.5.0

## Configuration
The goal of this breaking change was to make Gollum configuration files easier to maintain and easier to merge.
In addition to that several quirks and inconsistencies have been resolved.

### Plugin header
This change allows configs to be easier to merge which is requirement for future features.  
As of this change a new, mandatory field "Type" has been added.

**From**
```YAML
- "plugin.Type":
    ID: "pluginId"
```
**To**
```YAML
"pluginId":
    Type: "plugin.Type"
```

### Plural form and case sensitivity
In previous versions fields did not follow a rule when to use plural or singular.
In 0.5.0 plural means "one or more values" while singular means "only one value".
In addition to that all names are now case insensitive.

**From**
```YAML
- "plugin.Type":
    ID: "pluginId"
    Filter: 
        - "foo"
        - "bar"
    Formatter:
        - "foo"
        - "bar"
    Streams:
        - "foo"
        - "bar"
```
**To**
```YAML
"pluginId":
    type: "plugin.Type"
    filters:
        - "foo"
        - "bar"
    formatters:
        - "foo"
        - "bar"
    streams:
        - "foo"
        - "bar"
```

### Plugin fields
In earlier versions chaining formatters was done by nesting them via options.
This was confusing as the order was "upside down". In addition to that you could use every formatter only once.
This changes introduces a more natural order and allows formatters to be reused as often as necessary.
It also makes format.Forward obsolete. The same change applies to Filter.

**From**
```YAML
- "plugin.Type":
    ID: "pluginId"
    Formatter: "format.SECOND"
    SECONDOption: "foobar"
    SECONDFormatter: "format.FIRST"
```
**To**
```YAML
"pluginId":
    Type: "plugin.Type"
    Formatters: 
        - "format.FIRST"
        - "format.SECOND"
            Option: "foobar"
```

### Nested options
Some plugins had a set of options starting with the same prefix (e.g. file.Producer).
These options have now been grouped.

**From**
```YAML
- "plugin.Type":
    ID: "pluginId"
    RotateAfterHours: 10
    RotateSizeMB: 1024
    RotateAt: "00:00"
```
**To**
```YAML
"pluginId":
    Type: "plugin.Type"
    Rotate: 
        AfterHours: 10
        SizeMB: 1024
        At: "00:00"
```

## Plugins
The plugin system has been refactored to make plugins more consistent and to reduce the amount of work required to write a new plugin. This change introduced new subclasses and changed some of the basic interfaces.  
The shutdown process has been revamped to give plugins a better chance to cleanly shut down and to get rid of all their messages without the system having to care about stream loops.

### Configure
Error handling has been improved so that a plugin automatically reacts on missing or invalid values.
Errors are now collected in a stack and returned as a whole at the end of the function.

**From**
```Go
func (cons *Socket) Configure(conf core.PluginConfig) error {
	err := cons.ConsumerBase.Configure(conf)
	if err != nil {
		return err
	}

	flags, err := strconv.ParseInt(conf.GetString("Permissions", "0770"), 8, 32)
	cons.fileFlags = os.FileMode(flags)
	if err != nil {
		return err
	}
	return nil
}
```
**To**
```Go
func (cons *Socket) Configure(conf core.PluginConfigReader) error {
	cons.SimpleConsumer.Configure(conf)
	flags, err := strconv.ParseInt(conf.GetString("Permissions", "0770"), 8, 32)
	conf.Errors.Push(err)
	return conf.Errors.OrNil()
}
```