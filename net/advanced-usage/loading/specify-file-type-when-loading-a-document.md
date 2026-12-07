---
id: specify-file-type-when-loading-a-document
url: annotation/net/specify-file-type-when-loading-a-document
title: Specify file type when loading a document
weight: 2
description: "Open a document as a known file type and skip file type detection with LoadOptions.FileType in GroupDocs.Annotation for .NET."
keywords: specify file type, LoadOptions.FileType, file type detection, open document as type, GroupDocs.Annotation
productName: GroupDocs.Annotation for .NET
hideChildren: False
toc: True
---

GroupDocs.Annotation detects the type of a document before it opens it: from the file extension when you pass a file path, and from the document content when you pass a stream. When you already know the format, you can set it in [LoadOptions.FileType](https://reference.groupdocs.com/annotation/net/groupdocs.annotation.options/loadoptions/filetype/). The document is then opened as that type and the detection is skipped.

This helps when:

* the file has a wrong or missing extension, for example a Word document saved as `upload.tmp` or `document.pdf`;
* the stream content is detected as a different format, for example an e-mail message that starts like an MHT file;
* you open many documents of the same type from streams and do not want to spend time on detection.

{{< alert style="info" >}}`LoadOptions.FileType` is available since GroupDocs.Annotation for .NET 26.12. The default value is `FileType.Unknown`, which keeps the automatic detection.{{< /alert >}}

## Open a document from a stream as a given type

1. Create a [LoadOptions](https://reference.groupdocs.com/annotation/net/groupdocs.annotation.options/loadoptions/) instance with the file type, or set its `FileType` property.
2. Pass the document stream and the load options to the [Annotator](https://reference.groupdocs.com/annotation/net/groupdocs.annotation/annotator/) constructor.
3. Add annotations and save the document as usual.

{{< tabs "example1">}}
{{< tab "C#" >}}
```csharp
using (Stream stream = File.OpenRead("input.docx"))
using (Annotator annotator = new Annotator(stream, new LoadOptions(FileType.Docx)))
{
    AreaAnnotation area = new AreaAnnotation()
    {
        Box = new Rectangle(100, 100, 100, 100),
        BackgroundColor = 65535,
    };
    annotator.Add(area);
    annotator.Save("result.docx");
}
```
{{< /tab >}}
{{< /tabs >}}

## Open a file with a wrong extension

The file type set in the load options takes precedence over the file extension:

{{< tabs "example2">}}
{{< tab "C#" >}}
```csharp
// a Word document saved with the .pdf extension
LoadOptions loadOptions = new LoadOptions
{
    FileType = FileType.Docx
};

using (Annotator annotator = new Annotator("word-document.pdf", loadOptions))
{
    annotator.Add(new AreaAnnotation
    {
        Box = new Rectangle(100, 100, 100, 100),
        PageNumber = 0
    });
    annotator.Save("result.docx");
}
```
{{< /tab >}}
{{< /tabs >}}

`FileType` can be combined with the other load options, such as `Password`:

{{< tabs "example3">}}
{{< tab "C#" >}}
```csharp
LoadOptions loadOptions = new LoadOptions(FileType.Xlsx)
{
    Password = "1234"
};

using (Annotator annotator = new Annotator(stream, loadOptions))
{
    // ...
}
```
{{< /tab >}}
{{< /tabs >}}

{{< alert style="warning" >}}The document must actually be of the specified type. If it is not, opening or saving it fails with an exception from the format engine. The [Document.GetDocumentInfo](https://reference.groupdocs.com/annotation/net/groupdocs.annotation/document/getdocumentinfo/) method reports the specified type.{{< /alert >}}

The list of supported file types is available in the [FileType](https://reference.groupdocs.com/annotation/net/groupdocs.annotation/filetype/) class reference and on the [Supported Document Formats]({{< ref "annotation/net/getting-started/supported-document-formats.md" >}}) page.
