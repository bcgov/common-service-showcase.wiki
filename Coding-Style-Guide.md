# Coding Style Guide

In order to produce consistent, highly quality and readable code, our team follows certain coding styles and conventions. This document is a reflection of our team's commitment to continuous improvement. Please use this guide as a guidepost on how to keep the code reviews and the overall quality of code high.

## General Formatting

Independent of any programming languages, we strive to make sure that all of our source code content can be utilized in both Windows, Mac and Unix, with an emphasis on Unix conventions.

### Repository Files

In each of our repositories, we leverage the following tools in order to programatically enforce certain formatting and styles:

* [**.editorconfig**](https://editorconfig.org/) - General coding styles for consistency across IDEs.
  * *For Visual Studio Code users, you will need [this](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) extension*
* **.gitattributes** - Force all text files to use Unix style line endings. This is necessary in order to prevent many headaches on Windows as we code for Unix platforms. Most of the time, this file will only contain the following line: `* text=auto eol=lf`

If you are starting out a new repository, one of the first few commits should address adding the above two files into source control as it will help ensure all developers are able to produce consistently styled code.

### File Formatting

For all of our source code, please ensure that they adhere to the following guidelines:

* **Unix style line endings** - as that our deployment platform is Unix based, we want to ensure that all line endings use LF and not the Windows style CRLF ending. Make sure to check your git settings and have `autocrlf = true` or `autocrlf = input` ([ref](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_formatting_and_whitespace)).
* **Newline at end of source file** - All file should have a newline at the end of source. This mainly prevents the `\ No newline at end of file` message from showing up in Git diffs. However, we also follow this style as that it makes whitespace changes at the end of a file much more succinct, and also prevents any chance of older legacy parsers from choking on file reads due to a lack of an ending newline.
* **UTF-8 File encoding** - Unless there exists a reason to do otherwise, all source code shall be formatted in UTF-8 character encoding.
* **Use special characters inline** - Unless there exists a reason to do otherwise, it is best to use the special non-ASCII character directly as part of the code as it improves readability (i.e. `const units = 'μs';` vs `const units = '\u03bcs';`).

## Languages

### Javascript

#### Node.js

#### React

#### Vue

### YAML

#### OpenShift

### Groovy

### PostgreSQL
