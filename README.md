# Aurora.Wpf

Controls, behaviors and MVVM helpers for WPF applications. For other platforms see [Aurora.Avalonia](https://github.com/nanuit/Aurora.Avalonia).

```
dotnet add package Aurora.Wpf
```

Targets: .NET Framework 4.8 and .NET 6 to 10, Windows only. License: GPL-3.0-or-later.

## Contents

- [Overview](#overview)
- [View models and commands](#view-models-and-commands)
- [Window position](#window-position)
- [ExtendedDataGrid](#extendeddatagrid)
- [Selected items of a DataGrid](#selected-items-of-a-datagrid)
- [Other controls](#other-controls)
- [TreeControl](#treecontrol)
- [Enumerations in XAML](#enumerations-in-xaml)
- [Boolean to text](#boolean-to-text)
- [Message boxes](#message-boxes)
- [Connected devices](#connected-devices)
- [Known limitations](#known-limitations)

## Overview

| Namespace | Class | Purpose |
|---|---|---|
| `Aurora.Wpf` | `ViewModelBase`, `RelayCommand` | base class and command for MVVM |
| | `ExtendedDataGrid` | grid with zoom, automatic scrolling and copy menus |
| | `EnumerationExtension` | values of an enumeration in XAML |
| | `MessageEx` | message boxes with a common title |
| `Aurora.Wpf.Behaviors.WindowState` | `ManagePositions`, `StoredWindowState` | stores and restores the position of a window |
| `Aurora.Wpf.Behaviors.ExtendedDataGrid` | `DataGridSelectedItemsBehavior` | binds the selected rows of a grid |
| `Aurora.Wpf.Controls` | `AutoScrollListBox` | list that scrolls to new items |
| | `ExtendedTextBox`, `ZoomUserControl` | zoom with Ctrl and the mouse wheel |
| `Aurora.Wpf.Controls.Numeric` | `NumericUpDown` | input of an integer |
| `Aurora.Wpf.Controls.TreeControl` | `TreeControl`, `TreeItem` | tree as navigation for pages |
| `Aurora.Wpf.Converter` | `BoolToStringConverter` | shows one of two texts |
| `Aurora.Wpf.Device` | `DeviceMonitor`, `DeviceData`, `DeviceNotification` | reports connected and removed devices |

The examples use these prefixes:

```xml
xmlns:aurora="clr-namespace:Aurora.Wpf;assembly=Aurora.Wpf"
xmlns:controls="clr-namespace:Aurora.Wpf.Controls;assembly=Aurora.Wpf"
xmlns:numeric="clr-namespace:Aurora.Wpf.Controls.Numeric;assembly=Aurora.Wpf"
xmlns:tree="clr-namespace:Aurora.Wpf.Controls.TreeControl;assembly=Aurora.Wpf"
xmlns:converter="clr-namespace:Aurora.Wpf.Converter;assembly=Aurora.Wpf"
xmlns:state="clr-namespace:Aurora.Wpf.Behaviors.WindowState;assembly=Aurora.Wpf"
xmlns:grid="clr-namespace:Aurora.Wpf.Behaviors.ExtendedDataGrid;assembly=Aurora.Wpf"
xmlns:behaviors="http://schemas.microsoft.com/xaml/behaviors"
```

With .NET Framework 4.8 the behaviors are based on another library. There the last prefix is `xmlns:behaviors="http://schemas.microsoft.com/expression/2010/interactivity"`.

## View models and commands

```csharp
public class PersonViewModel : ViewModelBase
{
    private string m_Name = string.Empty;

    public PersonViewModel()
    {
        SaveCommand = new RelayCommand(_ => Save(), _ => Name.Length > 0);
    }

    public RelayCommand SaveCommand { get; }

    public string Name
    {
        get => m_Name;
        set
        {
            m_Name = value;
            OnPropertyChanged();
        }
    }

    private void Save() { }
}
```

WPF asks `CanExecute` again after inputs of the user. If the state changes otherwise, for example at the end of a background task, call `RaiseCanExecuteChanged`. It updates all commands of the application.

`VerifyPropertyName` reports a wrong property name with `Debug.Fail`, only in a debug build of Aurora.Wpf.

## Window position

```xml
<behaviors:Interaction.Behaviors>
  <state:ManagePositions Context="MyApplication" Activated="True" />
</behaviors:Interaction.Behaviors>
```

Add this to the window. Position, size and state are stored when it is closed and restored when it is opened. The file is `%LOCALAPPDATA%\Context\title of the window`, without `Context` the directory is `WindowState`.

The title is part of the path: it has to be set before the behavior, must not be empty, must be different for every window and may only contain characters allowed in file names.

## ExtendedDataGrid

```xml
<aurora:ExtendedDataGrid ItemsSource="{Binding Items}"
                         AutoScroll="True" MouseWheelFontZoom="True"
                         CopyLinesMenu="True" CopyCellsMenu="True">
  <aurora:ExtendedDataGrid.ContextMenu>
    <ContextMenu />
  </aurora:ExtendedDataGrid.ContextMenu>
</aurora:ExtendedDataGrid>
```

| Property | Effect |
|---|---|
| `AutoScroll` | scrolls to the last row when the content changes and removes the selection |
| `MouseWheelFontZoom` | Ctrl and the mouse wheel change the font size |
| `CopyLinesMenu` | menu item "Copy Line(s)" for the selected rows |
| `CopyCellsMenu` | menu item "Copy Cell(s)": the clicked column of all selected rows, one value per line |
| `ExpandLastColumn` | the last visible column fills the remaining space, but still grows with longer content |

`ExpandLastColumn` sets the `MinWidth` of the last column. It does nothing if a column has a star width like `*`, because the space is already used then.

The menu items are added to an existing context menu, so the grid needs one, even if it is empty as above. "Copy Cell(s)" works for objects and for a `DataTable`. "Copy Line(s)" and Ctrl+C use the `ToString` method of the objects.

The grid has no row for new entries and no grid lines by default; both can be changed with `CanUserAddRows` and `GridLinesVisibility`.

## Selected items of a DataGrid

`DataGrid.SelectedItems` cannot be bound. This behavior makes it possible in both directions:

```xml
<DataGrid ItemsSource="{Binding Items}">
  <behaviors:Interaction.Behaviors>
    <grid:DataGridSelectedItemsBehavior SelectedItems="{Binding SelectedItems}" />
  </behaviors:Interaction.Behaviors>
</DataGrid>
```

The property of the view model has the type `IList` and gets a new list with every change. To select rows, assign a new list; changes inside the list are not noticed.

## Other controls

```xml
<controls:AutoScrollListBox ItemsSource="{Binding Messages}" AutoScroll="True" />
<controls:ExtendedTextBox MouseWheelFontZoom="True" AcceptsReturn="True" />
<numeric:NumericUpDown Minimum="0" Maximum="100" Value="{Binding Count, Mode=TwoWay}" />
```

- `AutoScrollListBox` scrolls to the last item when the content changes and removes the selection.
- `ExtendedTextBox` changes the font size with Ctrl and the mouse wheel.
- `ZoomUserControl` is a base class for own user controls. With Ctrl and the mouse wheel it scales the whole content if `MouseWheelFontZoom` is `True`, and changes the font size if it is `False`.
- `NumericUpDown` accepts integers from `Minimum` (0) to `Maximum` (the largest `int`). The arrow keys and buttons change the `Value` by 1. Events: `ValueChanged`, `IncreaseClicked` and `DecreaseClicked`.

## TreeControl

`TreeControl` shows the content of the selected `TreeItem`, like a `TabControl` with a tree instead of tabs:

```xml
<tree:TreeControl MenuWidth="150" ContentPadding="8">
  <tree:TreeItem Header="General" Content="general settings" />
  <tree:TreeItem Header="Files">
    <tree:TreeItem Header="Search">
      <tree:TreeItem.Content>
        <TextBlock Text="{Binding SearchPath}" />
      </tree:TreeItem.Content>
    </tree:TreeItem>
  </tree:TreeItem>
</tree:TreeControl>
```

The elements inside a `TreeItem` are its children, the page is its `Content`. If an item without content is selected, the last page stays visible. The page has the data context of the `TreeControl`; the `TreeItem` itself does not, so its `Header` cannot be bound to the view model. The idea is from this [article](https://www.codeproject.com/tips/1096924/tabcontrol-with-treeview-navigation).

| Class | Properties |
|---|---|
| `TreeControl` | `Items`, `SelectedItem`, `SelectedIndex` (path like `0,2`), `SetSelectedIndex(0, 2)` |
| | appearance: `ContentPadding`, `MenuWidth`, `ContentWidth`, `MenuBorderThickness`, `MenuBackground`, `MenuBorderBrush`, `ContentBorderThickness`, `ContentBackground`, `ContentBorderBrush` |
| `TreeItem` | `Id`, `Header`, `Content`, `Items`, `IsExpanded` (true by default), `IsSelected` |

An own `ControlTemplate` needs a `TreeView` named `PART_TreeView`. A new `TreeItem` has the `Opacity` 0, an own template has to change it if it shows the items themselves.

## Enumerations in XAML

```csharp
public enum Priority
{
    [Description("not important")] Low,
    Normal,
    High
}
```

```xml
<ComboBox ItemsSource="{Binding Source={aurora:Enumeration {x:Type local:Priority}}}"
          DisplayMemberPath="Description" SelectedValuePath="Value"
          SelectedValue="{Binding Priority}" />
```

Every `EnumerationMember` has a `Value` and a `Description`. Without the attribute the description is the name of the value. `EnumType` is the enumeration.

## Boolean to text

```xml
<converter:BoolToStringConverter x:Key="BoolToString" />
```

```xml
<TextBlock Text="{Binding IsOnline, Converter={StaticResource BoolToString}, ConverterParameter=online;offline}" />
```

The parameter is required and contains the texts for `true` and `false`. If a text contains a semicolon, set another `Separator`.

## Message boxes

```csharp
MessageEx.Title = "My application";

MessageEx.ShowMessage("Done.");
MessageEx.ShowErrorMessage("The file is missing.");
MessageBoxResult answer = MessageEx.ShowMessage("Continue?", "Question", MessageBoxButton.YesNo, MessageBoxImage.Question);
```

`Title` is used by all calls without a title, it is "Program" by default.

## Connected devices

```csharp
DeviceMonitor monitor = new DeviceMonitor(window, DeviceNotification.DbtDeviceType.Port);
monitor.DeviceArrival += device => Console.WriteLine($"connected: {device.Data}");
monitor.DeviceRemoval += device => Console.WriteLine($"removed: {device.Data}");
```

The window needs a handle: create the monitor in `OnSourceInitialized` or later, not in the constructor of the window. Call `Dispose` when it is no longer needed.

| `DeviceType` | `Data` |
|---|---|
| `Port` | name of the port, e.g. `COM3` |
| `Volume` | `Media` or `Net` and the drive letter, e.g. `Media E` |
| `DeviceInterface` | device path |
| `Handle`, `Oem` | empty |

Without a type all devices are reported. One USB device can raise several events of different types. If several drives arrive in one event, only the first letter is reported.

`DeviceNotification` contains the functions and structures of Windows used for this. It is only needed to process the messages of a window yourself: `RegisterDeviceNotification`, `UnregisterDeviceNotification`, `GetDevice` and `FirstDriveFromMask`, with the message `c_WmDevicechange` and the events in `DbtEventType`. The structures are `DevBroadcastHdr`, `DevBroadcastVolume`, `DevBroadcastPortFixed`, `DevBroadcastPortVariable`, `DevBroadcastDeviceinterfaceFixed` and `DevBroadcastDeviceinterfaceVariable`, the flags of a volume are in `Dbtf`.

## Known limitations

- `ManagePositions` does not support screens left of or above the primary one: the window is moved to the primary screen. For a maximized window the size of the maximized window is stored.
- `NumericUpDown`: a minus sign cannot be typed first; type the digits and then the minus sign in front of them. Until a value is entered it shows 0, even if `Minimum` is larger.
- `DeviceMonitor` stores its registration statically: use only one at a time.
- The texts of the copy menus are English and cannot be changed.
