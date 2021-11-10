## Description
A collection of all the extracted info from a CS file

| Public Variables | Description |
| --- | --- |
| List<FieldExtraction> Fields | All the extracted field info |
| List<MethodExtraction> Methods | All the extracted method info |
| ClassExtraction Class | All the extracted class info. If this is null, then it may be an enum. If that's the case, the Enum variable may have a value set in it |
| EnumExtraction Enum | The extracted enum info. This is only set if Class is null. |






