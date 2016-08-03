# Adding files to the game

There are two primary ways of adding files. The first is through the [AddFilesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/AddFilesModule) and the other is through using an `add.xml` file in your mod overrides. This follows a particular structure, similar to the one used in the [AddFilesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/AddFilesModule), except it is the root node and doesn't support the `directory` parameter.

NOTE: If you're adding a model you must have a cooked_physics file with the same name! Even if it is empty!

## Example

```xml
<table>
    <texture path="path/to/my/texture" force="true/false" load="true/false" unload="true/false" reload="true/false"/>
</table>
```
