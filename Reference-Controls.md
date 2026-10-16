# Controls reference

Every control in Visualised 1.0.1, with its properties and events. Generated from the engine itself (`tools/make_reference.py`).

Set a property in the form (`Background=#FFFFFF`) or from a script (`Vml("SetProperty", "btnGo", "Background", "#FFFFFF")`); read it with `GetProperty`. An event's value is the script to run (`OnClick=SaveIt`).

**Controls:** [Border](#border) · [Button](#button) · [Canvas](#canvas) · [CheckBox](#checkbox) · [ComboBox](#combobox) · [ContextMenu](#contextmenu) · [DataGrid](#datagrid) · [DockPanel](#dockpanel) · [Frame](#frame) · [Grid](#grid) · [Image](#image) · [ListBox](#listbox) · [MenuItem](#menuitem) · [MenuTheme](#menutheme) · [ProgressBar](#progressbar) · [RadioButton](#radiobutton) · [Rectangle](#rectangle) · [ScrollViewer](#scrollviewer) · [Slider](#slider) · [Splitter](#splitter) · [StackPanel](#stackpanel) · [TextBlock](#textblock) · [TextBox](#textbox) · [Timer](#timer) · [TinyMenu](#tinymenu) · [TreeView](#treeview) · [Window](#window)

## Every control

Most controls have these as well as their own.

| Property | Kind | What it does |
|---|---|---|
| `Background` | colour | the track behind it |
| `BorderBrush` | colour | an edge round the window |
| `BorderThickness` | thickness | Its edge's width: one number, or left,top,right,bottom. |
| `Class` | text | shared @Style names (vml/styles.py) |
| `CornerRadius` | number | How rounded its corners are, in pixels. |
| `Foreground` | colour | the bar |
| `GradientDirection` | choice (Down, Right, Diagonal, Up, Left) | Which way GradientTo runs. |
| `GradientTo` | colour | Background fades into this |
| `HoverBackground` | colour | with the pointer over it |
| `HoverForeground` | colour | Its text colour under the pointer. |
| `Opacity` | number (slider) (0 to 100) | 100 solid .. 0 see-through |
| `Shadow` | number (slider) (0 to 10) | 0 none .. 10 floating |
| `ShadowColour` | colour | black unless said |
| `ShadowStyle` | choice (Soft, 3D, Glow) | Soft (the default), 3D (a solid edge below, as if raised) or Glow (light all round). |
| `Style` | text | CSS for this control alone |
| `IsEnabled` | true/false | false stops it Default `true`. |
| `IsVisible` | true/false | Shown, or hidden. Default `true`. |
| `ToolTip` | text | Text shown when the pointer rests on it. |
| `Height` | number | Its height, in pixels. |
| `HorizontalAlignment` | choice (Stretch, Left, Center, Right) | Where it sits across a panel's space. |
| `Margin` | thickness | Space outside it: one number, or left,top,right,bottom. |
| `MinHeight` | number | The shortest it can be, in pixels. |
| `MinWidth` | number | The narrowest it can be, in pixels. |
| `VerticalAlignment` | choice (Stretch, Top, Center, Bottom) | Where it sits up and down a panel's space. |
| `Width` | number | Its width, in pixels. |
| `X` | number | Where it is now, from the left, in pixels (read only). |
| `Y` | number | Where it is now, from the top, in pixels (read only). |
| `FontFamily` | text | The typeface. |
| `FontSize` | number | Text size, in pixels. |
| `FontWeight` | choice (Thin, ExtraLight, Light, Normal, Medium, SemiBold, Bold, ExtraBold, Black) | How bold the text is. |

## Border

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Padding` | thickness | Space inside it, between its edge and what it holds: one number, or left,top,right,bottom. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Button

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Content` | text | What a button or check box says. |
| `Padding` | thickness | Space inside it, between its edge and what it holds: one number, or left,top,right,bottom. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnClick`, `OnGotFocus`, `OnKeyDown`, `OnKeyUp`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Canvas

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## CheckBox

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Content` | text | What a button or check box says. |
| `IsChecked` | true/false | Ticked, or not. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnChecked`, `OnClick`, `OnGotFocus`, `OnKeyDown`, `OnKeyUp`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## ComboBox

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Items` | list | Its list, comma-separated: Items=Red,Green,Blue. |
| `SelectedIndex` | number | Which item is chosen, from 0 (-1: none). |
| `SelectedItem` | text | The chosen item (a DataGrid: its row, as JSON). |
| `Database` | text | which opened database it asks; empty = the main one |
| `ItemsSource` | text | a query (or a script) that fills the control: see vml/data.py |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnKeyDown`, `OnKeyUp`, `SelectionChanged`

## ContextMenu

*Menus* · holds other controls

| Property | Kind | What it does |
|---|---|---|
| `AttachTo` | text | The control this menu opens on, when it's right-clicked. |

**Events:** `OnOpened`

## DataGrid

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Columns` | list | Its column headings, comma-separated. |
| `Items` | list | Its list, comma-separated: Items=Red,Green,Blue. |
| `RowCount` | number | How many rows it has (read only). |
| `SelectedIndex` | number | Which item is chosen, from 0 (-1: none). |
| `SelectedItem` | text | The chosen item (a DataGrid: its row, as JSON). |
| `SelectedValue` | text | The chosen row's value. |
| `Database` | text | which opened database it asks; empty = the main one |
| `ItemsSource` | text | a query (or a script) that fills the control: see vml/data.py |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnContextMenu`, `OnDoubleClick`, `OnKeyDown`, `OnKeyUp`, `SelectionChanged`

## DockPanel

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `LastChildFill` | true/false | The last control fills the space that's left. Default `true`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Frame

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Text` | text | The text shown (or typed, in a TextBox). |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Grid

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `ColumnDefinitions` | text | A Grid's columns, comma-separated. |
| `RowDefinitions` | text | A Grid's rows, comma-separated. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Image

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Stretch` | choice (Uniform, Fill, UniformToFill, None) | How a picture fits its box: Uniform (all of it, in proportion), Fill, UniformToFill (fills it, cropped), None. |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Source` | text | A picture: a file beside the form, a web address, or a data: address. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## ListBox

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `AlternatingRows` | true/false | Every other row shaded, for easier reading. |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Items` | list | Its list, comma-separated: Items=Red,Green,Blue. |
| `SelectedIndex` | number | Which item is chosen, from 0 (-1: none). |
| `SelectedItem` | text | The chosen item (a DataGrid: its row, as JSON). |
| `Database` | text | which opened database it asks; empty = the main one |
| `ItemsSource` | text | a query (or a script) that fills the control: see vml/data.py |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnContextMenu`, `OnDoubleClick`, `OnKeyDown`, `OnKeyUp`, `SelectionChanged`

## MenuItem

*Menus* · holds other controls

Has the properties [every control](#every-control) has, or most of them.

| Property | Kind | What it does |
|---|---|---|
| `IsSeparator` | true/false | A line between menu items, instead of an item. |
| `Header` | text | The heading text. |
| `Shortcut` | text | A menu item's key, such as Ctrl+S. |
| `Text` | text | The text shown (or typed, in a TextBox). |

**Events:** `OnClick`

## MenuTheme

*Menus*

Has the properties [every control](#every-control) has, or most of them.

| Property | Kind | What it does |
|---|---|---|
| `PopupBackground` | colour | The background of the menus that drop down. |
| `PopupBorder` | colour | The edge of the menus that drop down. |

## ProgressBar

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `BarStyle` | choice (Solid, Blocks, Thin) | How the bar is drawn. Default `Solid`. |
| `Orientation` | choice (Horizontal, Vertical) | Vertical or Horizontal. Default `Horizontal`. |
| `ShowText` | true/false | the percentage, written on the bar |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `IsIndeterminate` | true/false | busy, for work of unknown length |
| `Maximum` | number | The highest its value can be. Default `100`. |
| `Minimum` | number | The lowest its value can be. Default `0`. |
| `Value` | number | Its value. Default `0`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## RadioButton

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Content` | text | What a button or check box says. |
| `GroupName` | text | Radio buttons with the same GroupName make one choice. |
| `IsChecked` | true/false | Ticked, or not. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnChecked`, `OnClick`, `OnGotFocus`, `OnKeyDown`, `OnKeyUp`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## Rectangle

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Fill` | colour | A shape's colour. |
| `Stroke` | colour | A shape's edge colour. |
| `StrokeThickness` | number | A shape's edge width, in pixels. |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## ScrollViewer

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `HorizontalScrollBarVisibility` | choice (Auto, Visible, Hidden, Disabled) | When the sideways scroll bar shows. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `VerticalScrollBarVisibility` | choice (Auto, Visible, Hidden, Disabled) | When the up-and-down scroll bar shows. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

## Slider

*Common*

Has the properties [every control](#every-control) has, or most of them.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Maximum` | number | The highest its value can be. Default `100`. |
| `Minimum` | number | The lowest its value can be. Default `0`. |
| `Value` | number | Its value. Default `0`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`, `ValueChanged`

## Splitter

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Thickness` | number | How wide the bar is, in pixels. |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `MinSize` | number | the smallest either side may become (60) |
| `Target` | text | the pane it resizes; empty = the one docked just before it |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnMoved`

## StackPanel

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Orientation` | choice (Vertical, Horizontal) | Vertical or Horizontal. |
| `Padding` | thickness | Space inside it, between its edge and what it holds: one number, or left,top,right,bottom. |
| `Spacing` | number | The gap between the controls it holds, in pixels. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## TextBlock

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Text` | text | The text shown (or typed, in a TextBox). |
| `Padding` | thickness | Space inside it, between its edge and what it holds: one number, or left,top,right,bottom. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |
| `TextAlignment` | choice (Left, Center, Right) | Left, Center or Right. |
| `TextWrapping` | choice (NoWrap, Wrap) | Wrap: long text runs onto more lines. NoWrap: one line. |

**Events:** `OnGotFocus`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`

## TextBox

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `AcceptsReturn` | true/false | A box of several lines: Enter starts a new line. |
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `IsPassword` | true/false | dots instead of what is typed |
| `IsReadOnly` | true/false | Can be read and selected, but not changed. |
| `Text` | text | The text shown (or typed, in a TextBox). |
| `Watermark` | text | Grey hint text, shown while the box is empty. |
| `Padding` | thickness | Space inside it, between its edge and what it holds: one number, or left,top,right,bottom. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |
| `TextWrapping` | choice (Wrap, NoWrap) | Wrap: long text runs onto more lines. NoWrap: one line. |

**Events:** `OnGotFocus`, `OnKeyDown`, `OnKeyUp`, `OnLostFocus`, `OnPointerMoved`, `OnPointerPressed`, `OnPointerReleased`, `TextChanged`

## Timer

*Common*

Has the properties [every control](#every-control) has, or most of them.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `Interval` | number | milliseconds between ticks Default `1000`. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnTick`

## TinyMenu

*Menus*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `OpenOnHover` | true/false | The menus open as the pointer passes over them. |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

## TreeView

*Common*

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `Focusable` | true/false | Can take the keyboard. |
| `IsExpanded` | true/false | Its items shown open. Default `true`. |
| `IsHitTestVisible` | true/false | Takes clicks (false: clicks go through to what's behind). Default `true`. |
| `Items` | list | Its list, comma-separated: Items=Red,Green,Blue. |
| `SelectedItem` | text | The chosen item (a DataGrid: its row, as JSON). |
| `Database` | text | which opened database it asks; empty = the main one |
| `ItemsSource` | text | a query (or a script) that fills the control: see vml/data.py |
| `Anchor` | choice (Top,Left, Top,Right, Bottom,Left, Bottom,Right, Top,Left,Right, Bottom,Left,Right, Top,Bottom,Left, Top,Bottom,Right, Top,Bottom,Left,Right) | The Canvas edges it keeps its distance from as the form is resized: anchored to both sides, it stretches. Default `Top,Left`. |
| `Canvas.Left` | number | Its place on a Canvas: pixels from the left. |
| `Canvas.Top` | number | Its place on a Canvas: pixels from the top. |
| `DockPanel.Dock` | choice (Left, Top, Right, Bottom) | The side of a DockPanel it docks to. |
| `Grid.Column` | number | Its column in a Grid, from 0. |
| `Grid.ColumnSpan` | number | How many Grid columns it spans. |
| `Grid.Row` | number | Its row in a Grid, from 0. |
| `Grid.RowSpan` | number | How many Grid rows it spans. |

**Events:** `OnContextMenu`, `OnDoubleClick`, `OnKeyDown`, `OnKeyUp`, `SelectionChanged`

## Window

*Containers* · holds other controls

Has the properties [every control](#every-control) has.

| Property | Kind | What it does |
|---|---|---|
| `AppBar` | true/false | Terms · About · version along the foot, with ⚠ when there's a newer one: vml/appbar.py Default `false`. |
| `LinkPass` | text | put in by Visualised Pro when it saves an app that uses Link: see vml/link.py |
| `Modal` | true/false | Opened as a dialog: the rest of the app waits until it closes. Default `false`. |
| `PhoneFit` | choice (Fit, None) | On a phone: Fit scales the form to the screen's width; None leaves it at its own size. |
| `Resizable` | true/false | applied by the engine when shown Default `true`. |
| `WebFit` | choice (Window, Fill) | as a web page on a phone: scale to the screen's width, or leave alone |
| `About` | text | a line or two for its About box |
| `AndroidKey` | text | which signing key it was last exported with: put in by the export |
| `AndroidPackage` | text | its package name as an Android app, to choose one's own (com.example.myapp) |
| `Icon` | text | a picture for the app: its icon on a phone, and its window's and tray's here |
| `Terms` | text | the app bar's Terms link |
| `Title` | text | The window's title. |
| `UpdateApk` | text | and of its phone app (an .apk's address) |
| `UpdateFrom` | text | where the newest copy of this form is (a .vml's address) |
| `Version` | text | the app's own version; a phone shows it beside the app |
| `WebAddress` | text | where the app is on the web, if it is: LinkAddress builds on it |
| `MaxHeight` | number | The tallest it can be, in pixels. |
| `MaxWidth` | number | The widest it can be, in pixels. |

**Events:** `OnClosing`, `OnKeyDown`, `OnKeyUp`, `OnOpened`
