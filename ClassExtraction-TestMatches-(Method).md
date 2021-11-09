## Function:
```cs
static ClassExtraction TestMatches(MatchCollection matches, string className, Func<Match, ClassExtraction> assembler)
```
## Description:
Test if one of the matches is a valid class extraction

Part of class [ClassExtraction](https://github.com/nickc01/Wiki-Page-Generator/wiki/ClassExtraction-(Script))

| Parameters | Description |
| --- | --- |
| matches | The matches to check over |
| className | The name of the class to check for |
| assembler | The function used for taking the match info and converting it into a <see cref="ClassExtraction"/> |
