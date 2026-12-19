---
uid: Codebelt.Extensions.Globalization.CultureInfoExtensions
example:
- *content
---
# CultureInfoExtensions

The following example shows how to enrich a culture with Windows NLS formatting information for consumer-facing date and number patterns.

```csharp
using System;
using System.Globalization;
using Codebelt.Extensions.Globalization;

namespace Demo;

public static class Sample
{
    public static void Main()
    {
        CultureInfo culture = CultureInfo.GetCultureInfo("da-DK");
        CultureInfo enriched = culture.UseNationalLanguageSupport();

        Console.WriteLine(enriched.DateTimeFormat.ShortDatePattern);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="a36797f580fe14f706eddc90"><a href="~/run-actions/a36797f580fe14f706eddc90/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/a36797f580fe14f706eddc90/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
