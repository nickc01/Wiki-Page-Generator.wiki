## Description
Common base class for anything that is extracted from a CS file

| Public Variables | Description |
| --- | --- |
| string CommentStuff | The comment related stuff that was found on the extracted code piece |
| CommentType CommentType | What type of comment has been extracted? |




| Public Functions | Description |
| --- | --- |
| [string TabsToSpaces()](https://github.com/nickc01/Wiki-Page-Generator/wiki/ExtractedInfo-TabsToSpaces-(Method)) | Converts all tabs into spaces |
| [string ValidatePath()](https://github.com/nickc01/Wiki-Page-Generator/wiki/ExtractedInfo-ValidatePath-(Method)) | Replaces "<" and ">" with "`" so it works better when uploaded to github |
| [CommentInfo PruneComments()](https://github.com/nickc01/Wiki-Page-Generator/wiki/ExtractedInfo-PruneComments-(Method)) | Prunes comments by removing all of the ugly XML stuff so it's much easier to read online |


