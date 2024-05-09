# DockPanel
Namespace ```SimpleDockUILayoutLibrary.Components```

## Description
```DockPanel``` is main component that contains root layout node. See [example usage](https://github.com/janpalka4/AdaptoUILibrary/wiki)

## Methods
Opens new ```DockContent``` window
```c#
public void OpenContentWindow(DockContentModel dockContent)
```
Closes ```DockContent``` window with given GUID
```c#
public void CloseContentWindow(string GUID)
```

# DockLayoutModel
Namespace ```SimpleDockUILayoutLibrary.Classes```

## Description
```DockLayoutModel``` is used to represent a layout node in dock layout tree structure

## Constructors
```c#
public DockLayoutModel()
```
```c#
public DockLayoutModel(DockLayoutType dockType, List<DockContentModel>? childContent, List<DockLayoutModel> childLayouts, DockLayoutModel? parent)
```
```c#
public DockLayoutModel(string guid)
```
```c#
public DockLayoutModel(DockLayoutType dockType, List<DockContentModel>? childContent, List<DockLayoutModel> childLayouts, DockLayoutModel? parent, string guid)
```