Implementing BeardLib is relatively simple, just use the calls outlined in the rest of the documentation as you require and include a form of this example below in your mod.txt.

```
"libraries" : [
        {
            "display_name" : "BeardLib",
            "identifier" : "beardlib",
            "optional" : "true/false"
        }
    ]
```

This will allow for BeardLib to be downloaded in-game through BLT, so you do not need to include BeardLib with your mods download. The 'optional' parameter defines whether your mod is fully dependant on BeardLib or if it is only needed for one feature. Should be used as false and true respectively.