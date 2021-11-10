## Function:
```cs
static EnumExtraction TestMatches(MatchCollection matches, string enumName, Func<Match, EnumExtraction> assembler)
```
## Description:
Test if one of the matches is a valid enum extraction

Part of class [EnumExtraction](https://github.com/nickc01/Wiki-Page-Generator/wiki/EnumExtraction-(Script))

| Parameters | Description |
| --- | --- |
| matches | The matches to check over |
| enumName | The name of the enum to check for |
| assembler | The function used for taking the match info and converting it into a <see cref="EnumExtraction"/> |
