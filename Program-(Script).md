## Description




| Private Variables | Description |
| --- | --- |
| string repoLink | The link to the repository online |
| const string | const string PAGE_LINK = @"https://github.com/nickc01/Wiki-Page-Generator/wiki/"; |




| Private Functions | Description |
| --- | --- |
| [void Main()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-Main-(Method)) | Main part of the program. USAGE: "Wiki Page Generator.exe" [REPO NAME] [DESTINATION DIRECTORY] [CS Script File 1] [CS Script File 2] [CS Script File 2] [etc...] |
| [void CreatePagesForMethods()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-CreatePagesForMethods-(Method)) | Creates pages for all the extracted methods of a class |
| [void CreateClassWikiPage()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-CreateClassWikiPage-(Method)) | Creates pages for all the extracted methods of a class |
| [AllExtractedInfo ExtractAllInfo()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-ExtractAllInfo-(Method)) | Extracts all possible class, method, and field information from a CS file |
| [string FindMostCommonIndent()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-FindMostCommonIndent-(Method)) | Will look through all the extracted methods, and find the most common indentation level. This is used to verify what methods/fields are a part of the class definition |
