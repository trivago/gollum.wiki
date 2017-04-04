# Breaking changes for 0.5.0

This document reflects the current development status and _will_ change until 0.5.0 is reaching a release candidate status.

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
    Category: 
        - "Foo"
        - "Bar"
    Streams:
        - "foo"
        - "bar"
```
**To**
```YAML
"pluginId":
    type: "plugin.Type"
    categories:
        - "Foo"
        - "Bar"
    streams:
        - "foo"
        - "bar"
```

### Plugin fields
In earlier versions chaining formatters was done by nesting them via options.
This was confusing as the order was "upside down". In addition to that you could use every formatter only once.
This changes introduces a more natural order and allows formatters to be reused as often as necessary.
It also makes format.Forward obsolete.  
In addition to that, filter and formatters have been merged into "modulators". This fixes the problem of applying filters before or after formatters that was previously fixed by adding e.g. a "FilterAfterFormat" field.

**From**
```YAML
- "plugin.Type":
    ID: "pluginId"
    Filter: "filter.Before"
    FilterAfterFormat: "filter.After"
    Formatter: "format.SECOND"
    SECONDOption: "foobar"
    SECONDFormatter: "format.FIRST"
```
**To**
```YAML
"pluginId":
    Type: "plugin.Type"
    Modulators:
        - "filter.Before"
        - "format.FIRST"
        - "format.SECOND"
            Option: "foobar"
        - "filter.After"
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

### Renaming of streams
A "stream" in 0.4.x has a double meaning. It denotes a stream of data, as well as a type of plugin that is used to route messages from one stream to another or simply to configure a certain stream of data in terms of formatting.  
To make it easier to talk about these to things the routing/configuring part (the plugins) are renamed to "router".

**From**
```YAML
- "stream.Broadcast":
    ID: "Splitter"
    Stream: "foo"
```

**To**
```YAML
"Splitter":
    Type: "router.Broadcast"
    Stream: "foo"
```

### Removal of gollum/shared
All types from the `github.com/trivago/gollum/shared` package have been moved to the new `github.com/trivago/tgo` package and subpackages. This allows us to re-use these types in other projects more easily and introduces a better structure.
This package is meant to be an extension to the Golang standard library and follows a "t-prefix" naming convention.
Everything that you would expect in e.g. the `sync` package will be placed in `tgo/tsync`.

**From**
```Golang
c := shared.MaxI(a,b)
spin := shared.NewSpinner(shared.SpinPriorityLow)
```
**To**
```Golang
c := tmath.MaxI(a,b)
spin := tsync.NewSpinner(tsync.SpinPriorityLow)
```

### Base classes
In version 0.4.x and earlier not all plugins had a base class. In 0.5.0 all plugins have base classes and existing base classes have been renamed.

**renamed**  
```
core.ConsumerBase -> core.SimpleConsumer  
core.ProducerBase -> core.BufferedProducer  
core.StreamBase   -> core.SimpleRouter
```
**new**
```
core.SimpleFilter       Filter base class
core.SimpleFormatter    Formatter base class
core.SimpleProducer     Producer without a channel
```

### Metrics
Metrics have been moved from gollum/shared to the tgo package. As of this `shared.Metric.*` has to be replaced by `tgo.Metric.*` and the package "github.com/trivago/tgo" has to be imported instead of "github.com/trivago/gollum/shared".  
Please note that "per second" metrics can now be added without additional overhead by using `tgo.Metric.NewRate(metricName, rateMetricName, time.Second, 10, 3, true)`. All custom "per second" metrics should be replaced with this function.

### Logging
Version 0.5.0 introduces scoped logging to make it clearer which plugin actually produced a log message.
As of this every plugin has a "Log" member in its base class.

**From**
```Go
Log.Error.Print("MyPlugin: Something's wrong")
```
**To**
```Go
plugin.Log.Error.Print("Something's wrong")
```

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