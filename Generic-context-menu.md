## Generic Context Menu

The Generic Context Menu is an MVC controller designed to manage all instances of context menus. Its primary objective is to provide a unified mechanism for rendering context menus across Decentraland. This ensures visual consistency and allows the menus to respond dynamically to real-time values, such as feature flags, without requiring the creation of new prefabs for each instance.

## Invocation

Like other MVC controllers, it is invoked by issuing a command through the `mvcManager`:

```csharp
mvcManager.ShowAsync(GenericContextMenuController.IssueCommand(new GenericContextMenuParameter()))
```

### Minimal Parameters
The minimal parameters required are:

1. A reference to the configuration class (`GenericContextMenu`).
1. A `Vector2` specifying the anchor position of the context menu.

### Optional Parameters
Additional optional parameters include:

1. A `Rect` that defines the usable space for the context menu (default is the full viewport). This parameter ensures that the menu's position avoids overlapping with the defined rectangle.
1. An action triggered when the context menu is shown.
1. An action triggered when the context menu is closed.
1. A task that, upon completion, closes the context menu (clicking outside the menu also closes it).

## Available Components
Currently, the following basic components are available:

1. Button with text and icon (`ButtonContextMenuControlSettings`)
1. Toggle with text (`ToggleContextMenuControlSettings`)
1. Graphical separator (`SeparatorContextMenuControlSettings`) – A simple grey line used as a divider.

Each component comes with its own set of configuration parameters. Default graphical settings are provided but can be overridden as needed. The minimum required parameters are those specific to the component (e.g. for a button are: text, sprite and an action).

Some components, like the toggle, support initial values. These can be set in their respective settings class before the context menu is invoked.

## Usage Example
Here is an example of how the context menu can be configured and used.

### Defining the Context Menu
```csharp
GenericContextMenu contextMenu = new GenericContextMenu()
    .AddControl(publicToggleSettings = new ToggleContextMenuControlSettings(
        view.publicToggleText, 
        toggleValue => SetPublicRequested?.Invoke(currentReelData, toggleValue)))
    .AddControl(new SeparatorContextMenuControlSettings())
    .AddControl(new ButtonContextMenuControlSettings(
        view.shareButtonText, 
        view.shareButtonSprite, 
        () => ShareToXRequested?.Invoke(currentReelData)))
    .AddControl(new ButtonContextMenuControlSettings(
        view.copyButtonText, 
        view.copyButtonSprite, 
        () => CopyPictureLinkRequested?.Invoke(currentReelData)))
    .AddControl(new ButtonContextMenuControlSettings(
        view.downloadButtonText, 
        view.downloadButtonSprite, 
        () => DownloadRequested?.Invoke(currentReelData)))
    .AddControl(new ButtonContextMenuControlSettings(
        view.deleteButtonText, 
        view.deleteButtonSprite, 
        () => DeletePictureRequested?.Invoke(currentReelData)));
```
### Setting an Initial Value
```chsarp
publicToggleSettings.SetInitialValue(cameraReelResponse.isPublic);
```

### Invoking the Context Menu
```csharp
mvcManager.ShowAsync(GenericContextMenuController.IssueCommand(
    new GenericContextMenuParameter(
        contextMenu, 
        buttonRectTransform.position,
        actionOnShow: () => isContextMenuOpen = true,
        actionOnHide: () =>
        {
            isContextMenuOpen = false;
            if (view.gameObject.activeSelf)
                HideControl();
        },
        closeTask: closeContextMenuTask?.Task)));
```