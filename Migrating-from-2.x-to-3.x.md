Starting with version 3.0.0 the library has a much better support for EPUB 3 books. Unfortunately, there are a few breaking changes between 2.x and 3.x version of the library due to the differences between EPUB 2 and EPUB 3.

## Summary

Feature / operation           |2.x                        |3.x
------------------------------|---------------------------|----------------------------------------------------------
EPUB 2 support                |full                       |partial
EPUB 3 support                |full                       |almost full (excluding some very esoteric features)
HTML content organization     |hierarchical               |linear
Access HTML content           |`book.Chapters`            |`book.ReadingOrder`
Determine the reading order   |`book.Chapters`            |`book.ReadingOrder`
Table of contents / navigation|`book.Chapters`            |`book.Navigation`
Navigation headers            |not applicable             |`EpubNavigationItem.Type == EpubNavigationItemType.HEADER`
EPUB 2 navigation raw schema  |`EpubNavigation Navigation`|`Epub2Ncx Epub2Ncx`
EPUB 3 navigation raw schema  |not applicable             |`Epub3NavDocument Epub3NavDocument`

## Reading order

The main difference is the way to access the book content and to determine its reading order. Previously in order to print the whole text of the book you would write something like this:

```csharp
public void PrintBook(EpubBook book)
{
    foreach (EpubChapter chapter in book.Chapters)
    {
        PrintChapter(chapter);
    }
}

private void PrintChapter(EpubChapter chapter)
{
    Console.WriteLine(GetChapterText(chapter));
    Console.WriteLine();
    foreach (EpubChapter subChapter in chapter.SubChapters)
    {
        PrintChapter(subChapter);
    }
}

private string GetChapterText(EpubChapter chapter)
{
    HtmlDocument htmlDocument = new HtmlDocument();
    htmlDocument.LoadHtml(chapter.HtmlContent);
    StringBuilder sb = new StringBuilder();
    foreach (HtmlNode node in htmlDocument.DocumentNode.SelectNodes("//text()"))
    {
        sb.AppendLine(node.InnerText.Trim());
    }
    return sb.ToString();
}
```

This code is based on the assumption that every chapter in the table of contents (`book.Chapters`) is represented by exactly one HTML file and there are no HTML files in the book that are not listed in the table of contents. This is no longer true in EPUB 3. (Strictly speaking this wasn't true in EPUB 2 either but all of the books I could find obeyed the previous assumption.)

Now if you want to print the whole text of the book, you would write something like this:

```csharp
public void PrintBook(EpubBook book)
{
    foreach (EpubTextContentFile textContentFile in book.ReadingOrder)
    {
        PrintTextContentFile(textContentFile);
    }
}

private void PrintTextContentFile(EpubTextContentFile textContentFile)
{
    Console.WriteLine(GetTextContentFileText(textContentFile));
    Console.WriteLine();
}

private string GetTextContentFileText(EpubTextContentFile textContentFile)
{
    HtmlDocument htmlDocument = new HtmlDocument();
    htmlDocument.LoadHtml(textContentFile.Content);
    StringBuilder sb = new StringBuilder();
    foreach (HtmlNode node in htmlDocument.DocumentNode.SelectNodes("//text()"))
    {
        sb.AppendLine(node.InnerText.Trim());
    }
    return sb.ToString();
}
```

The main differences here are:
1. It uses the new linear data structure (`book.ReadingOrder`) to access all HTML files and determine their reading order instead of previous hierarchical data structure (`book.Chapters`). **The code is no longer recursive.**
2. It decouples the table of contents from the book's reading order. Now there could be HTML files not included in the table of contents or one chapter could be split into multiple HTML files with the table of contents pointing to the first file of the chapter.

## Navigation

As mentioned previously, the table of contents is now separate from the HTML content and its reading order. This means that previously you would use the table of contents (`book.Chapters`) for navigation within the book, to access the HTML content, and to determine the reading order. Now the HTML content and the reading order are the responsibilities of the new `book.ReadingOrder` property while the table of contents can be used only for the navigation purposes. To reflect this, the `book.Chapters` property was renamed to the `book.Navigation`.

To summarize:

Operation                     |2.x property   |3.x property
------------------------------|---------------|-------------------
Access HTML content           |`book.Chapters`|`book.ReadingOrder`
Determine the reading order   |`book.Chapters`|`book.ReadingOrder`
Table of contents / navigation|`book.Chapters`|`book.Navigation`

## Navigation headers

EPUB 3 allows to have the headers in the table of contents. The headers are just the text labels that can be shown in the table of contents of the book. They usually represent the titles of the book sections with no text content associated with them. To reflect this feature, the `EpubNavigationItem` class now has the property `Type` that can be either `EpubNavigationItemType.LINK` or `EpubNavigationItemType.HEADER`. Links are the items in the table of contents that point to a HTML content file (via the `Link` property) while the headers do not.

## Schema changes

EPUB 2 uses the [NCX (Navigation Center eXtended) schema](http://www.idpf.org/epub/20/spec/OPF_2.0.1_draft.htm#Section2.4.1) based on the DAISY/NISO Standard to describe the table of contents. It has been deprecated in the EPUB 3 in favor of HTML 5 based [EPUB Navigation Document schema](http://www.idpf.org/epub/301/spec/epub-contentdocs.html#sec-xhtml-nav) which is completely different from the EPUB 2 NCX. To reflect this change the `EpubSchema` now has two properties: `Epub2Ncx` (previously named `Navigation`) and `Epub3NavDocument` for EPUB 2 and EPUB 3 schemas respectively. The differences of these schemas are abstracted in the common `EpubNavigationItem` class which is available through the `EpubBook.Navigation` property.