## Function:
```cs
static void TestMatches(MatchCollection matches, List<EnumFieldExtraction> listToAddTo, Func<Match, EnumFieldExtraction> assembler)
```
## Description:
Tests if the matches are valid, and adds them to the the listToAddTo parameter  of they are valid

Part of class [EnumFieldExtraction](https://github.com/nickc01/Wiki-Page-Generator/wiki/EnumFieldExtraction-(Script))

| Parameters | Description |
| --- | --- |
| matches | The matches to check over |
| listToAddTo | A list of all the extracted fields. This method will add it's own extractions to this list |
| assembler | The function used for taking the match info and converting it into a <see cref="EnumFieldExtraction"/> |
