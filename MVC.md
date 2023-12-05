We use a pretty traditional approach for handling views:

## Controller

All `Controllers` should inherit `ControllerBase<TView, TInputData>` (if they accept input parameters) or `ControllerBase<TView>` (if they don't require them).

### View Instantiation

`Controller` is bound to the view instance: it's not shared between multiple views.

```
        public delegate TView ViewFactoryMethod();

        protected ControllerBase(ViewFactoryMethod viewFactory)
        {
            this.viewFactory = viewFactory;
            State = ControllerState.ViewHidden;
        }
```

By default, there are two shortcuts to produce `TView` from the prefab:
- Lazily

```
        public static ViewFactoryMethod CreateLazily<TViewMono>(TViewMono prefab, Transform root) where TViewMono: MonoBehaviour, TView =>
            () => Object.Instantiate(prefab, Vector3.zero, Quaternion.identity, root);
```

- Pre-warmed

```
        public static ViewFactoryMethod Preallocate<TViewMono>(TViewMono prefab, Transform root, out TViewMono instance) where TViewMono: MonoBehaviour, TView
        {
            TViewMono instance2 = Object.Instantiate(prefab, Vector3.zero, Quaternion.identity, root);
            instance = instance2;
            instance2.HideAsync(CancellationToken.None, true).Forget();
            return () => instance2;
        }
```


Responsibilities of the controller:

### Blur and Focus

### Connection with ECS

## View

## Model

## MVC Manager

`MVCManager` is a storage of controllers and an entry for showing a particular view.

### Windows Stack Manager

`WindowStackManager` provides capabilities for maintaining stacks for different view types. It's sub-ordinate to `MVCManager` and should not be used outside of it.

### Sorting Layer

The sorting layer defines how the corresponding view behaves in the Windows Stack. For each type, there is a different unique logic under the hood:
- `Persistent` views are always rendered behind everything else and once shown can't be hidden. They are rendered in the same order and should not overlap. 
  - `Minimap` is a good example of a `Persistent` View.
- `Fullscreen` views are rendered in front of the `Persistent` layer.
  - When a `Fullscreen` view is pushed into the stack all `Popups` get hidden and all `Persistent` views get `Blurred`.
  - When a `Fullscreen` view closes all `Persistent` views receive `Focus`
- `Popup`
  - There could be several `Popups` in the stack. The next popup pushed is drawn above the previous one
  - `Popup` receives a `Blur` signal when it gets obscured by a new `Popup`; and `Focus` when it becomes the highest in the hierarchy 
  - There is a special `IPopupCloserView` that exists in a single copy and provides the capability of closing the top-most pop-up by clicking on the background
- `Overlay` views are always drawn above every other view.
  - When the `Overlay` is pushed it hides `Fullscreen` and `Popup` views
  - When the `Overlay` is popped no automatic recovery for hidden views is performed

### How to show a view

To show a view a respective `ShowCommand<TView, TInputData>` should be passed into the `UniTask ShowAsync<TView, TInputData>(ShowCommand<TView, TInputData> command)` method.

`Controller` is bound with a view type and input arguments' type one to one: thus, to prevent argument mismatch `IssueCommand(TInputData inputData)` from the typed `Controller` should be used, e.g.:

```
mvcManager.ShowAsync(ExplorePanelController.IssueCommand(new ExplorePanelParameter(ExploreSections.Navmap))).Forget()
```

## Testability

## Sub-ordinate controllers

