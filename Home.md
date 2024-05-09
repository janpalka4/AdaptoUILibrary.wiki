Welcome to the AdaptoUILibrary wiki!

## Installation
Install the library into your app startup
```c#
builder.Services.AddSimpleDockLayoutLibrary();
```
Add following stylesheet
```html
<link rel="stylesheet" href="_content/SimpleDockUILayoutLibrary/scss/theme.light.css"/>
```
Add following script at the end of the body
```html
<script src="_content/SimpleDockUILayoutLibrary/ts/sdui-lib.js"></script>
```
## Example usage
Creating blank ```DockPanel``` and opening ```DockContent``` windows
```razor
<DockPanel @ref="DockPanel"/>

@code {
    private DockPanel DockPanel { get; set; }

    protected override void OnAfterRender(bool firstRender)
    {
        if (firstRender)
        {
            //Open content windows
            DockContentModel dc1 = new DockContentModel("Content1") { ContentType = typeof(ExampleComponent) };
            DockContentModel dc2 = new DockContentModel("Content2") { ContentType = typeof(ExampleComponentSecond) };
            DockContentModel dc3 = new DockContentModel("Content3") { ContentType = typeof(ExampleComponentSecond) };
            DockContentModel dc4 = new DockContentModel("Content4") { ContentType = typeof(ExampleComponent) };

            DockPanel.OpenContentWindow(dc1);
            DockPanel.OpenContentWindow(dc2);
            DockPanel.OpenContentWindow(dc3);
            DockPanel.OpenContentWindow(dc4);
        }
        base.OnAfterRender(firstRender);
    }
}
```

