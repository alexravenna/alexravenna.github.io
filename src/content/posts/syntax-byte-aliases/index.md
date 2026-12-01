---
title: 'SyntaxByte: .NET Project Aliases'
published: 2026-11-22
draft: true
series: 'Syntax Bytes'
tags: ['syntax-bytes', 'dotnet', 'regex',]
---


.csproj:

`<ProjectReference Include="..\xxxx.csproj" Aliases="otherApi" />`


.cs:

`extern alias otherApi;`

using OtherContext = otherApi::Other.API.OtherContext
