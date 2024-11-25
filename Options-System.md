This page describes the options system through which randomization options are defined in code. It has no relevance to players of the randomizer.

# Goals

There are a couple primary goals of the options system that dictated how it was designed:
1. __Zero marginal cost__. Adding new options should require minimal new code, and to the greatest extent possible if a feature is needed by most or all options (e.g. it appears in the UI, it's saved and loaded, etc.), it should be done for you with _no_ per-option code.
1. __Strong references__. The IDE should be able to recognize all options and their types. It should be able to provide autocomplete and it should be able to update all references to an option if the option's name changes. While this was fully achieved in code, the IDE is not able to identify references in AXAML files, so if options are moved or renamed references in those files must be updated manually.
1. __All in one place__. Options with simple effects should have simple code to implement them, all consolidated in a single place. There should be no need for simple options to have implementations spanning multiple source files or code in obscure locations that must be searched for, everything should be at the option definition itself.

# Options Design

From the point of view of users of the system (i.e. those implementing options), the options system starts with `RandomizationSettings`. This class is the root of the randomization options hierarchy and is the top level `OptionGroup`. In addition to various data needed for the options system infrastructure, it contains the second-level option groups such as `GameplayOptions`, `SpriteOptions`, etc.

`RandomizationSettings.SettingsPreset` refers to the current settings preset (e.g. tournament settings), if one is selected. The settings preset will automatically be applied to options values, so the primary purpose of this property is to get the preset name when needed.

`RandomizationSettings` also contains a handful of old-style options that do not use the new options system, such as `RomSearchPath` and `CreateLogFile`. Unlike new-style options, these old options are not updated in real-time, but are copied from `AppConfigurationSettings` when generation of a new seed begins (as before).

It is important that there is exactly 1 `RandomizationSettings` instance in the randomizer, as this allows all options to be uniquely identified by reference. This instance can be found through `AppConfigurationSettings.RandomizationSettings` (where it's constructed), `MainWindowViewModel.Settings`, and `RandomizationContext.Settings`.

## OptionGroup

`OptionGroup` is the base class for subclasses that contain options. Options that are a direct part of that group are properties in that subclass, while an `OptionGroup` can also contain properties that are other `OptionGroup`s. `OptionGroup` exists to 1. create a more logical options hierarchy without requiring extremely long globally unique option names, and 2. so that item templates can be applied in Avalonia to generate the UI for an entire group of options automatically. _Order matters_ in the new option system, and the order options appear in the `OptionGroup` dictate how they will appear in the UI (at least for options with auto-created UI) and flags.

Users of the options system will generally refer to children of the group directly via their properties, but for some special cases `OptionGroup` contains several key properties:
- `Options` is an enumerable list of all options directly contained by the group. Primarily used by the options system.
- `AutoCreateOptions` is the enumerable list of directly contained options that should have their UI auto-created. This list exists to be bound to `ItemsControl`s in Avalonia.
- `Subgroups` is an enumerable list of all direct subgroups in the group. Primarily used by the options system.

### OptionGroup Attributes

The `CosmeticOptionGroup` attribute can be applied to a subclass to indicate that the options it directly contains are cosmetic, and will e.g. appear in the cosmetic flags rather than gameplay flags.

## Option

An option is a single setting in the randomizer that may be altered by the user or randomized to alter the generated seed. Specifically, it has the following properties:
- `BaseValue` is the value set by the user and shown on the UI*.
- `Randomize` is set by the user and determines whether the option's value will be randomly chosen*.
- The read-only `Value` is the final value of the option, and is what must be used in generating the seed.
- The read-only `DefaultValue` specifies the default value `BaseValue` will be set when running the randomizer for the first time. This value is the first parameter to the constructor when creating the option.

However, the options a user sets may not be the ones which are actually applied. If a preset is selected, a given option may by overridden, and has the following relevant properties.
- `Override` dictates whether the option is currently overridden by a preset.
- `OverrideRandomize` and `OverrideValue` take effect over `Randomize` and `BaseValue` when `Override` is enabled.
- `UiRandomize` and `UiValue` are what is directly shown (and bound to) in the UI. They show either the base or overridden values, depending on the current preset state. When written to they either write to the base values or are read-only when overridden.

### Option Types

All options derive from the `IOption`, `Option`, and sometimes `IEnumOption` base classes. Their values may in principle be any type, but currently only boolean and enum options are implemented.

#### Booleans

Boolean options use the `BoolOption` class. There isn't much to say about this class as it's as just described, with all value properties of type `bool`.

#### Enums

The template class `EnumOption<T>` represents options which may take any of a number of specific values. Here `T` is an `enum` type which will be the value of the option e.g. `BaseValue`.

In addition to the standard option properties, `EnumOption` contains the following additional properties:
- The static `Values` and non-static `EnumValues` contain the list of valid values of `T`. Note that this is a list, and its indices are not necessarily the numeric values (e.g. `(int)value`) of the enum values.
- The static `EnumValueIdcs` contains a dictionary of enum values to their indices in the `Values`/`EnumValues` list. Primarily used by the system infrastructure.

Each value of the enum `T` should have a `Description` attribute, as this provides the text used by the default UI display for that value.

### Option Attributes

There are several useful attributes that may be applied to options, with more coming in the future.
- `Description` provides the text that will be shown for the option in the UI for auto-created options, e.g. "Hide Stage Names".
- `Tooltip`, if present, provides the text for the tooltip for the option.
- `SaveOption` specifies whether an option should be saved between runs, or whether the option should restore its default value each time the randomizer is loaded. By default options are saved and loaded.
- `CreateControl` and `NoCreateControl` specify whether controls for the option should be auto-generated in the UI. By default options will have controls created. If disabled, the option will either require a custom UI implementation or not appear in the UI at all.

### Action Attributes

A number of additional attributes allow options with simple effects to be implemented though attributes alone with no additional code required, at least on the randomizer side. These attributes are not unique, and any number of attributes (and for most attributes any number of the same attribute) may be specified for a single option. These fall into 2 categories.

#### Option attributes

Option attributes are applied at the option level.

- `DefineValueSymbol` defines an assembly symbol with the numeric value of the option in the `mm2r.inc` file. This symbol may then be referenced in the various assembly modules.
- `WriteValueToRom` writes the numeric value of the option to a byte in the ROM at the specified file offset. This is similar to `DefineValueSymbol`, but allows data in the ROM to be modified without a corresponding assembly module.

#### Value attributes

Value attributes are applied when the option they are applied to has a value specified by the `OptionValue` attribute property. For convenience, if `OptionValue` is left null for a boolean option, the action attribute will be applied when the option is true.

- `DefineSymbol` `.define`s an assembly symbol in the `mm2r.inc` file. The symbol may optionally be given a value with the `Value` property, else the symbol will be defined with no value and can only be used with `.ifdef`.
- `AssembleFile` adds an assembly module to ROM. The module path is relative to `Resources.Asm`. As a rule of thumb, modules for options should go in the `Resources.Asm.Options` directory.
- `PatchRom` writes the specified byte(s) to the ROM at the specified location. The byte(s) may either be a single byte, a byte array, or a hex string.
- `ApplyOneIpsPerDir` takes a path to a subdirectory of the `Resources` directory and for each directory in it randomly selects 1 IPS file to apply. If the `AllowNone` property is true (the default) it is possible for none of the IPS in each directory to be selected, and no IPS will be applied for that directory. If the `RebaseIps` property is true, patches in each IPS in the common bank will be relocated to the expanded ROM's common bank (the IPS is made for vanilla MM2); if false, patches will not be relocated (the IPS is specific to MM2R); if unspecified, patches to the common bank will be relocated only if the no patch in the IPS falls outside the bounds of the vanilla ROM.

# Options Presets

The options system allows options presets to be defined which specify forced values for options. This replaces the old tournament modes and are not limited in number, allowing for any number of uses. Currently every preset must define all non-cosmetic options (this is in part to ensure that the person creating tournament presets does not forget some options), though presets that only set some options could potentially be implemented in the future.

The `SettingsPresets` singleton class (found at `MainWindowViewModel.SettingsPresets`) defines the set of presets, each represented by a `SettingsPreset`. While it is less than desirable to define the set of presets in code (as opposed to something like an XML file), this was the only way to ensure strong references in the preset system.

In addition to the options themselves, a `SettingsPreset` is defined by the name used in the UI, optionally a tournament title screen name that will be shown in the MM2 title screen, and optionally a `SettingsPreset` to base on. The latter option allows for e.g. multiple modes within the same tournament to share many option presets without having to copy and paste them, though it is strongly recommended to _not_ base a preset on another unrelated preset.

As `OptionPreset` instances are not strongly typed, helper functions exist to make defining them strongly typed. In particular, the `SettingsPresets.NewPreset` function has overloads for creating presets for enum options.