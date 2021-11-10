## Description
Main program for generating wiki page documentation



| Private Variables | Description |
| --- | --- |
| ConcurrentDictionary<string, List<string>> totalPages | A list of all the pages that have been generated |
| string repoLink | The link to the repository online |




| Private Functions | Description |
| --- | --- |
| [void Main()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-Main-(Method)) | Main part of the program. USAGE: "Wiki Page Generator.exe" [REPO NAME] [DESTINATION DIRECTORY] [CS Script File 1] [CS Script File 2] [CS Script File 2] [etc...] |
| [void CreatePagesForMethods()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-CreatePagesForMethods-(Method)) | Creates pages for all the extracted methods of a class |
| [void CreateEnumWikiPage()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-CreateEnumWikiPage-(Method)) | Creates a page for the extracted enum |
| [void CreateClassWikiPage()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-CreateClassWikiPage-(Method)) | Creates a page for the extracted class |
| [AllExtractedInfo ExtractAllInfo()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-ExtractAllInfo-(Method)) | Extracts all possible class, method, and field information from a CS file |
| [string FindMostCommonIndent()](https://github.com/nickc01/Wiki-Page-Generator/wiki/Program-FindMostCommonIndent-(Method)) | Will look through all the extracted methods, and find the most common indentation level. This is used to verify what methods/fields are a part of the class definition |
