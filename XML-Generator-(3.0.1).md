There is now a new XML generator you can use to generate XML templates for the plugins you intend to use.  The generator will construct an XML file that has all of the available options set to their defaults (if available).  However, take care to ensure you keep only the options you intend to use and be sure they are set correctly.  Some options will appear in the template with a value, but that value may not be valid.  When generating, you can also optionally include comments describing each option and it's possible values and default value.

The new generator is part of the ecs-sync-ctl tool and invoked like so:

```
usage: java -jar ecs-sync-ctl-{version}.jar --xml-gen <output-file>
       [--xml-comments] [--xml-source <source-prefix>] [--xml-filters
       <filter-list>]  [--xml-target <target-prefix>]
    --xml-comments                  Adds descriptive comments to the
                                    generated config file
    --xml-filters <filter-list>     A comma-delimited list of names of
                                    filters to use as the source in the
                                    generated config file (optional)
    --xml-gen <output-file>         Generates a verbose XML config file
                                    for the specified plugins
    --xml-source <source-prefix>    The prefix for the storage plugin to
                                    use as the source in the generated
                                    config file
    --xml-target <target-prefix>    The prefix for the storage plugin to
                                    use as the target in the generated
                                    config file
```