## Real life example

You can find a working example [here](https://github.com/shedaniel/AutoConfig/blob/1.14/src/main/java/me/sargunvohra/mcmods/autoconfig1u/example/ExampleModMenuCompat.java).

![screenshot](https://i.imgur.com/Nw3I2yt.png)

## Installation

Add the dependency to your build.gradle.

Latest version string: [![badge](https://api.bintray.com/packages/shedaniel/cloth-config-2/autoconfig1u/images/download.svg)](https://bintray.com/shedaniel/cloth-config-2/autoconfig1u/_latestVersion)

Latest Cloth Config: [Files](https://www.curseforge.com/minecraft/mc-mods/cloth-config/files)

```groovy
repositories {
    jcenter()
    maven { url "https://dl.bintray.com/shedaniel/autoconfig1u/" }
}

dependencies {
    modCompile "net.fabricmc:fabric:${project.fabric_version}"
    modCompile "me.shedaniel.cloth:config-2:${project.cloth_config_version}"
    modCompile "me.sargunvohra.mcmods:autoconfig1u:${project.auto_config_version}"

    // optional but recommended: jar-in-jar
    // make sure you're on Loom 0.2.1 or later
    include "net.fabricmc:fabric:${project.fabric_version}"
    include "me.shedaniel.cloth:config-2:${project.cloth_config_version}"
    include "me.sargunvohra.mcmods:autoconfig1u:${project.auto_config_version}"

    // not required, but we want to see our config screen
    modCompile "io.github.prospector:modmenu:${project.mod_menu_version}"
}
```

## Usage

### Create a config class

```java
@Config(name = "modid")
class ModConfig implements ConfigData {
    boolean toggleA = true;
    boolean toggleB = false;
    
    @ConfigEntry.Gui.CollapsibleObject
    InnerStuff stuff = new InnerStuff();
    
    @ConfigEntry.Gui.Excluded
    InnerStuff invisibleStuff = new InnerStuff();
    
    static class InnerStuff {
        int a = 0;
        int b = 1;
    }
}
```

The GUI generator works with `boolean`, `int`, `long`, `double`, `float`, `String`, and `enum` types by default. You can also use it with nested objects by adding the `@CollapsibleObject` annotation to the object's field. You can register your own providers if those default ones aren't sufficient for you.

Serialization works with any types supported by Jankson/Gson/Toml4j. If that's not sufficient, you can customize those serialization handlers the same way you would if you used them directly.

### Add lang strings

Auto Config automatically generates lang keys for your config GUI. An example lang file for the above example config looks like this:

```json
{
    "text.autoconfig.autoconfig.title": "Auto Config Example",
    "text.autoconfig.autoconfig.option.toggleA": "Toggle A",
    "text.autoconfig.autoconfig.option.toggleB": "Toggle B",
    "text.autoconfig.autoconfig.option.stuff.a": "A",
    "text.autoconfig.autoconfig.option.stuff.b": "B"
}
```

In general, the option lang key format looks like:

```
text.autoconfig.<config_name>.option.<option_name>
```

Nested option fields names get appended to the end of their parent field's lang key with a `.` separator.

### Register your config

Register the config before you use it, ideally in your mod's init function. There are three built-in serializers for you to choose from, or you can provide your own.

```java
AutoConfig.register(ModConfig.class, Toml4jConfigSerializer::new);
```
or
```java
AutoConfig.register(ModConfig.class, GsonConfigSerializer::new);
```
or
```java
AutoConfig.register(ModConfig.class, JanksonConfigSerializer::new);
```

### Read your config

Do this wherever you want to use your config. This must be called AFTER registration.

```java
ModConfig config = AutoConfig.getConfigHolder(ModConfig.class).getConfig();
```

### Generate ModMenu config screen

Integrate with ModMenu to generate the config GUI. Don't forget to register this entrypoint in your *fabric.mod.json*. See https://github.com/Prospector/ModMenu for details on how to do that.

```java
@Environment(EnvType.CLIENT)
class ModMenuIntegration implements ModMenuApi {

    @Override
    public Optional<Supplier<Screen>> getConfigScreen(Screen screen) {
        return Optional.of(AutoConfig.getConfigScreen(ModConfig.class, screen));
    }
}
```

### Annotation reference

#### <span>&#64;</span>Config

This MUST be attached to your config class. It defines the file name of your config, minus the extension.

#### <span>&#64;</span>Config.Gui.Background

This may be attached to your config class. If attached, it'll set the background texture for your config.

#### <span>&#64;</span>Config.Gui.CategoryBackground

Any number of these may be attached to your config class. If attached, it'll set the background texture for a specific category in your config.

#### <span>&#64;</span>ConfigEntry.Category

This may be attached to a config field. If attached, it'll set the top level category of the config field. Categories are listed in the order they're first defined.

#### <span>&#64;</span>ConfigEntry.BoundedDiscrete

This may be attached to an `int` or `long` config field. If attached, it'll render that config entry as a slider instead of a free number field. It takes a required `max` argument, and an optional `min` which defaults to `0`.

#### <span>&#64;</span>ConfigEntry.Gui.Excluded

This may be attached to a config field. If attached, it'll exclude that field from the config gui.

#### <span>&#64;</span>ConfigEntry.Gui.TransitiveObject

This may be attached to any Object config field. If attached, all of that inner object's fields will appear at the same level as this field.

#### <span>&#64;</span>ConfigEntry.Gui.CollapsibleObject

This may be attached to any Object config field. If attached, all of that inner object's fields will appear in a collapsible subcategory. It takes an optional `startExpanded` parameter to determine whether the subcategory is open or closed when the config screen is opened. It defaults to `false`.

#### <span>&#64;</span>ConfigEntry.Gui.Tooltip

This may be attached to any config field. If attached, it'll set a tooltip for that field. The tooltip text is defined in your lang file. It takes an optional parameter `count`, which is the number of text rows in your tooltip. Default is `1`.

#### <span>&#64;</span>ConfigEntry.Gui.PrefixText

This may be attached to any config field. If attached, it'll inject a static text entry into the gui above that field's entry in the config. The text content is defined in your lang file.

#### Special case: Comment

If you attach Jankson's `@Comment` annotation to a field, the `String` you pass as a parameter will be applied directly as a tooltip, without lang key generation. If you're using the `JanksonConfigSerializer`, the comment will also appear in the serialized config.

### Advanced usage

#### Validation

Implement `validatePostLoad()` in your config class to correct and validate your fields after deserialization. Prefer correction over validation, but throw a `ValidationException` if the config can not be corrected. If a config fails to validate (`ValidationException` is thrown), the default config will be loaded but not saved and an error will be logged.

#### Multi-file configs

There's a `PartitioningSerializer` included to partition your config into multiple files within a directory. When using `PartitioningSerializer`, your top level config class must inherit from `PartitioningSerializer.GlobalData` and every field in that top level class must be of a type that inherits from `ConfigData` and is annotated with `@Config`.

##### Definition

```java
@Config(name = "modid")
class ModConfig extends PartitioningSerializer.GlobalData {
    @ConfigEntry.Category("module_a")
    @ConfigEntry.Gui.TransitiveObject
    ModuleAConfig moduleA = new ModuleAConfig();
    
    @ConfigEntry.Category("module_b")
    @ConfigEntry.Gui.TransitiveObject
    ModuleBConfig moduleB = new ModuleBConfig();
}

@Config(name = "module_a")
class ModuleAConfig implements ConfigData {
    /* your config fields here */
}

@Config(name = "module_b")
class ModuleBConfig implements ConfigData {
    /* your config fields here */
}
```

##### Registration

```java
AutoConfig.register(
    ModConfig.class,
    PartitioningSerializer.wrap(JanksonConfigSerializer::new)
);
```

#### Custom gui handlers

These can only be done on the client, so put it in a `ClientModInitializer` or something.

```java
ConfigGuiRegistry registry = AutoConfig.getGuiRegistry(CONFIG_NAME);
```

##### GuiProvider

A `GuiProvider` is a handler that maps fields to gui entries. 

```java
registry.registerAnnotationProvider(...); // apply based on the presence of an annotation
registry.registerPredicateProvider(...); // apply based on a certain Predicate<Field>
registry.registerTypeProvider(...); // apply to a certain type
```

If multiple registered providers apply to the same field, the priority is as follows: Annotation, then Predicate, then Type. If multiple providers of a single category apply, the first one that was registered will be used. Custom registered providers always take priority over the built-in providers.

##### GuiTransformer

A `GuiTransformer` is a handler that maps a generated gui entry to a new gui entry. It can also apply some modifications to the passed entry and return the same reference.

```java
registry.registerAnnotationTransformer(...); // apply based on the presence of an annotation
registry.registerPredicateTransformer(...); // apply based on a certain Predicate<Field>
```

All matching transformers are applied in order of registration. Custom registered transformers always apply before built-in ones.