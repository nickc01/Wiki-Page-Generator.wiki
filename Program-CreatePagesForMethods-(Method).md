## Function:
```cs
static void CreatePagesForMethods(DirectoryInfo outputDir, AllExtractedInfo info, List<string> addedPagesList)
```
## Description:
Creates pages for all the extracted methods of a class

Part of class [Program](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-(Script))

| Parameters | Description |
| --- | --- |
| outputDir | The output directory the files will be placed in |
| info | The info that has been extracted from the CS file |
| addedPagesList | A list of all the pages that have been added. This method will add to this list when it adds its own page |
