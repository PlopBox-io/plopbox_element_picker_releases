# PlopBox Element Picker

A small Windows tray tool that grabs the **AutomationId** or **Name** of any UI
element on your screen and copies it to your clipboard, so you can paste it
straight into your [FlaUI](https://github.com/FlaUI/FlaUI) tests. Hold a key,
hover, let go - done.

Built and shared for free by [Fadi Helal](https://plopbox.io) at
[PlopBox](https://plopbox.io).

## Download

Grab the latest `PlopBoxElementPicker-<version>-win-x64.exe` from the
[**Releases**](../../releases/latest) page.

It is a self-contained single file: no installer and no .NET runtime to set up.

## Install and run

1. Download the `.exe` from the latest release.
2. (Optional) Verify it against the `.sha256` file in the same release:

   ```powershell
   Get-FileHash .\PlopBoxElementPicker-<version>-win-x64.exe -Algorithm SHA256
   ```

3. Run it. It lives in your system tray, near the clock.

## How to use it

1. Press **Ctrl + Alt + P** (or right-click the tray icon → **Activate picker**).
2. Switch to the app you want to inspect.
3. Hold **Control** and hover. A highlight box and info card follow your cursor.
4. Let go of **Control** over the element you want. Its AutomationId (or Name) is
   on your clipboard.
5. Need a nested element? Hold **Ctrl + Shift** for a deep scan.
6. Turn it off with **Ctrl + Alt + O** when you are done.

Drop the value straight into FlaUI:

```csharp
var button = window.FindFirstDescendant(cf => cf.ByAutomationId("submitButton"));
// or, when the element only has a name
var label = window.FindFirstDescendant(cf => cf.ByName("Total"));
```

## Requirements

- Windows 10 or 11 (x64)

## License

Free to use for any purpose - personal or commercial.

You may not resell this tool or redistribute it as your own product. If you want
to bundle it in a paid product or need access to the source to collaborate, reach
out at [contact@plopbox.io](mailto:contact@plopbox.io).

Copyright (c) 2026 Fadi Helal / PlopBox (https://plopbox.io)

## More from PlopBox

This is one of several free and paid developer tools coming from PlopBox. For
more, visit **[plopbox.io](https://plopbox.io)**.
