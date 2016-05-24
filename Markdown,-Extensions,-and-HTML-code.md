# Markdown Flavor

[DocFX](http://dotnet.github.io/docfx/) supports "DocFX Flavored Markdown" (DFM). It is 100% compatiable with GitHub Flavored Markdown, and adds some additional functionality, including cross reference and file inclusion.

# Getting started with Markdown

Here are two great tutorials for Markdown and GitHub Flavored Markdown:
* [Introduction to Markdown by John Gruber](http://daringfireball.net/projects/markdown/syntax)
* [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/)

#Markdown editor

You can use any editor you like to edit Markdown. Some suggestions include: [MarkdownPad](http://markdownpad.com/), [Visual Studio Code](https://www.visualstudio.com/en-us/products/code-vs.aspx), [Markdown Mode](https://visualstudiogallery.msdn.microsoft.com/0855e23e-4c4c-4c82-8b39-24ab5c5a7f79).

Most of them provide live preview functionality so that you can get an idea of what the rendered output will look like.

# Markdown extensions supported by Open Publishing

The following list represents the list of supported extensions in Open Publishing.

## File Include

You can include other file parts into a documentation file. The included file has to be written in DFM syntax.

> YAML headers are **NOT** supported when the file is referenced.

There are three types of file inclusion: inline, block, and image.

### Inline

Inline file inclusion is in the following syntax, in which `<title>` stands for the title of the included file, and `<filepath>` stands for the file path of the included file (within the repo).

The file path can be either an absolute file path or a relative file path.

`<filepath>` can be wrapped by `'` or `"`. 

> For inline file inclusion, the file included will be considered as containing only inline tags - e.g. `###header` will not be transformed because `<h3>` is a block tag, while `[a](b)` will be transformed to `<a href='b'>a</a>` because `<a>` is an inline tag.

```
...Other inline content... [!include[<title>](<filepath>)]
```