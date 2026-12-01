---
title: 'SyntaxByte: .NET Project Aliases'
published: 2026-11-22
draft: true
series: 'Syntax Bytes'
tags: ['syntax-bytes', 'dotnet']
---

```csharp
RequestType = identifier switch
{
    { } when identifier.StartsWith('2') => RequestType.A,
    { } when identifier.StartsWith('3') => RequestType.B,
    { } when identifier.StartsWith('5') => RequestType.C,
    _ => RequestType.Invalid,
};
```