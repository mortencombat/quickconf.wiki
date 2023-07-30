# Requirements

## Need to haves
- Support reading configuration from toml file
- Support reading configuration from dict (eg. for testing)
- Support use by dependency-injector
- Support setting defaults
- Support validation
  (if validation fails, issue warning and use default value if available,
  raise exception if default value not available)
- Should support both:
  - Read-only (immutable)
  - Updateable with ability to export/save to file
    (this would be relevant fx for use with a GUI with user-configurable settings)
- Ability to export/save configuration

## Nice to haves
- Read configuration file path from ENV
- Read configuration from ENV
- Settings as typed, compile-time attributes
  (preferably using . notation, alternatively map _ to .)
- Support run-time access using . notation with __getattr__
- Limit options to predefined list
- Optionally, settings as read-only attributes (eg. immutable)
- Support attribute access using [], eg. __getitem__()
- Move scaffolding/implementation to separate package

# Implementation
## Relevant frameworks
- tomllib
- Dynaconf

## Planned implementation

Default behaviour will be to read all settings from toml/dict.
Options can be specified explicitly, in a list of options. In this case, supported options can be:
  a) Limited to specified options
  b) Include all options in toml/dict

By default, options are accessible as attributes (via __getattr__) and via indexing (via __getitem__).
Options can also be added explicitly to configuration, to support IDE autocomplete and typing.
This requires subclassing of Configuration.
