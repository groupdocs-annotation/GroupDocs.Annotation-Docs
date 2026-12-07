---
id: system-requirements
url: annotation/net/system-requirements
aliases:
    - /annotation/net/getting-started/system-requirements/
title: System Requirements
weight: 4
description: "It does not require any external software or third party tool to be installed"
keywords: annotation,
productName: GroupDocs.Annotation for .NET
hideChildren: False
toc: True
---
## Overview

GroupDocs.Annotation for .NET does not require any external software or third party tools to be installed. Just follow one of the way as described in [Development Environment, Installation and Configuration]({{< ref "annotation/net/getting-started/installation.md" >}}).

## Supported Operating Systems

GroupDocs.Annotation for .NET supports any 32-bit or 64-bit operating system where .NET or .NET Core is installed including, but not limited to:

### Windows

*   Microsoft Windows 2003 and later
*   Microsoft Windows Vista ( x64, x86)
*   Microsoft Windows XP ( x64, x86)
*   Microsoft Windows 7 ( x64, x86)
*   Microsoft Windows 8, 8.1 ( x64, x86)
*   Microsoft Windows 10 ( x64, x86)

### Linux

*   Linux (Ubuntu, OpenSUSE, CentOS and others)

### Mac

*   Mac OS X

## Supported Frameworks

GroupDocs.Annotation for .NET ships a separate build for each of the following target frameworks. The `GroupDocs.Annotation` NuGet package selects the matching build for your project automatically.

| Build | Use with | NuGet runtime package |
|---|---|---|
| `net462` | .NET Framework 4.6.2 – 4.7.2 | `GroupDocs.Annotation.Net462` |
| `net48` | .NET Framework 4.8, 4.8.1 (since 26.12) | `GroupDocs.Annotation.Net48` |
| `net6.0` | .NET 6, .NET 7 | `GroupDocs.Annotation.Net60` |
| `net8.0` | .NET 8, .NET 9 | `GroupDocs.Annotation.Net80` |
| `net10.0` | .NET 10 and later (since 26.12) | `GroupDocs.Annotation.Net100` |

{{< alert style="info" >}}Microsoft ends support for .NET Framework 4.6.2 on January 12, 2027. The `net462` build will be shipped as deprecated for a few more months after that date and then removed; .NET Framework 4.8 will become the minimum supported .NET Framework version. We recommend moving .NET Framework projects to 4.8.{{< /alert >}}

Earlier versions of GroupDocs.Annotation also supported .NET Framework 2.0 and 3.5 (until 22.5), .NET Framework 4.0 – 4.5.2, .NET Core 3.1 and .NET Standard 2.1.

## Development Environments

GroupDocs.Annotation for .NET can be used to develop applications in any development environment that targets the .NET platform, but the following environments are explicitly supported:

*   Microsoft Visual Studio 2010 and later
*   Microsoft Visual Studio for Mac
*   Rider from JetBrains

