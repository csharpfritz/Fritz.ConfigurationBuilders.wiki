# INI Configuration Builder

The first configuration builder available in the package is the INI file configuration builder.

This module allows INI files to be used to load application configuration data for use in .NET projects using the standard ConfigurationManager interface.

## Configuration

To add the ability to read INI files to your project, include a reference to the IniConfigurationBuilder as follows:

```xml
<configBuilders>
  <builders>
    <add name="Ini" 
         type="Fritz.ConfigurationBuilders.IniConfigurationBuilder, Fritz.ConfigurationBuilders"
         location="config.ini" />
  </builders>
</configBuilders>
```

## Required Fields

*  **location**: The location of the file on disk to be read

## Optional Fields

*  **iniSection**: The name of the section of the INI file to read data from, defaults to the global section or the section that does not have a label (eg: [MySection]) above it.
*  **mode**: The mode in which data should be loaded.  Allowed values: greedy, strict.  Default value: strict
   *  _Strict mode_:  Only replace values that have the same key as a key in the INI file
   *  _Greedy mode_:  Replace any matching values and add all other values to the collection

## Notes

*  In strict mode, if a key is found in the config file of the format: _"section_key"_ and the INI file has a section named _section_ with a child setting named _key_ then that value shall be replaced in the .NET config.

## Samples

See additional sample code running in [/samples/sample-ini](../..//tree/master/samples/sample-ini) 