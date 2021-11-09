## Function:
```cs
static void TestMatches(MatchCollection matches, List<MethodExtraction> listToAddTo, bool refreshIndentation, Func<Match, MethodExtraction> assembler)
```
## Description:
Tests if the matches are valid, and adds them to the the listToAddTo parameter  of they are valid

Part of class [MethodExtraction](https://github.com/nickc01/Wiki-Page-Generator/wiki/MethodExtraction-(Script))

| Parameters | Description |
| --- | --- |
| matches | The matches to check over |
| listToAddTo | A list of all the extracted fields. This method will add it's own extractions to this list |
| refreshIndentation | Should this function refresh the indentation of all the methods in the <paramref name="listToAddTo"/> list |
| assembler | The function used for taking the match info and converting it into a <see cref="MethodExtraction"/> |
