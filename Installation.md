## Installation
To use this framework. add nuget package:
``` powershell
Install-Package Rasyidf.Localization
```
Then register the the services on App.cs

```cs
public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);
        // set the language packs folder and default language
        LocalizationService.Current.Initialize("Assets", "en-US");
    }
    ...
}
```