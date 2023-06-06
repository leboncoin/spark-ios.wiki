# Button

# Icon Button

# Checkbox
The checkbox component is comprised of a box and label. If there is a group of checkboxes, a group label can be added.

## Usage
Checkboxes are available both in UIKit and SwiftUI. For standalone usage there are `CheckboxUIView` and `CheckboxView`. For group usage - `CheckboxUIGroupView` and `CheckboxGroupView`.

### CheckboxUIView/CheckboxView
Checkbox has customisable parameters in initialisation:
* `text`: The checkbox text.
* `checkedImage`: The tick-checkbox image for checked-state.
* `checkboxPosition`: Positions the checkbox on the leading or trailing edge of the view.
* `theme`: The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `state`: The control state describes whether the checkbox is enabled or disabled as well as options for displaying success and error messages. `.enabled` by default.
* `selectionState`: `CheckboxSelectionState` is either selected, unselected or indeterminate.

### CheckboxUIGroupView/CheckboxGroupView
Group view has next parameters:
* `title`: An optional group title displayed on top of the checkbox group.
* `checkedImage`: The tick-checkbox image for checked-state.
* `items`: An array containing of multiple `CheckboxGroupItemProtocol`. Each array item is used to render a single checkbox.
* `layout`: The layout of the group can be horizontal or vertical.
* `checkboxPosition`: The checkbox is positioned on the leading or trailing edge of the view.
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `accessibilityIdentifierPrefix`: All checkbox-views are prefixed by this identifier followed by the `CheckboxGroupItemProtocol`-identifier.

# Radio-button
Component used when only one choice may be selected in a series of options.

## Usage
Radio buttons are available both in UIKit and SwiftUI. For standalone usage there are `RadioButtonUIView` and `RadioButtonView`. For grouped usage - `RadioButtonUIGroupView` and `RadioButtonGroupView`.

### RadioButtonUIView/RadioButtonView
Radio button has customisable parameters in initialisation:
* `theme`: The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `id`: A unique ID identifing the value of the item
* `label`: A text describing the value
* `selectedID`: A binding to which the id of the radio button will be assigned when selected.
* `state`: The current state, default value is `.enabled`
* `labelPosition `: `RadioButtonLabelPosition ` is either left or right. `.right` by default

### RadioButtonUIGroupView/RadioButtonGroupView
Group view has next parameters:
* `theme`: The theme defining colors and layout options.
* `title`: An option string. The title is rendered above the radio button items, if it is not empty.
* `selectedID`: a binding to the selected value.
* `items`: A list of `RadioButtonItem` — simple struct for defining radio buttons.

### Examples
#### RadioButtonUIGroupView

```
private lazy var radioButtonItems: [RadioButtonItem<String>] = [
        RadioButtonItem(id: "1",
                        label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard"),
        RadioButtonItem(id: "2",
                        label: "2 Radio button / Enabled",
                        state: .enabled),
        RadioButtonItem(id: "3",
                        label: "3 Radio button / Disabled",
                        state: .disabled),
        RadioButtonItem(id: "4",
                        label: "4 Radio button / Error",
                        state: .error(message: "Error")),
        RadioButtonItem(id: "5",
                        label: "5 Radio button / Success",
                        state: .success(message: "Success")),
        RadioButtonItem(id: "6",
                        label: "6 Radio button / Warning",
                        state: .warning(message: "Warning")),
]

let groupView = RadioButtonUIGroupView(
            theme: self.theme,
            title: "Radio Button Group (UIKit)",
            selectedID: self.selectedId,
            items: self.radioButtonItems,
            radioButtonLabelPosition: .right
        )

let stackView = UIStackView()
stackView.axis = .vertical
stackView.alignment = .leading
stackView.translatesAutoresizingMaskIntoConstraints = false
stackView.addArrangedSubview(groupView)
```

#### RadioButtonGroupView

```
@State var selectedID: Int = 1
var body: some View {
    VStack {
        RadioButtonGroupView(
            theme: self.theme,
            title: "Radio Button Group",
            selectedID: self.$selectedID,
            items: [
                RadioButtonItem(id: 1,
                                label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard"),
                RadioButtonItem(id: 2,
                                label: "2 Radio button / Enabled",
                                state: .enabled),
                RadioButtonItem(id: 3,
                                label: "3 Radio button / Disabed",
                                state: .disabled),
                RadioButtonItem(id: 4,
                                label: "4 Radio button / Error",
                                state: .error(message: "Error")),
                RadioButtonItem(id: 5,
                                label: "5 Radio button / Success",
                                state: .success(message: "Success")),
                RadioButtonItem(id: 6,
                                label: "6 Radio button / Warning",
                                state: .warning(message: "Warning")),
            ])
    }
}
```

#### RadioButtonUIView
```
var selectedIdValue: String = ""
var selectedId: Binding<String> = Binding<String>(
   get: {
       return self.selectedIdValue
   }
   set: {
       self.selectedIdValue = $0
   }
}

let radioButton = RadioButtonUIView(theme: self.theme, id: "23", label: "Test Label", selectedID: self.selectedId)

let stackView = UIStackView()
stackView.axis = .vertical
stackView.alignment = .leading
stackView.translatesAutoresizingMaskIntoConstraints = false
stackView.addArrangedSubview(radioButton)
```

#### RadioButtonView

```
@State var selectedID: Int = 1

var body: some View {
    VStack {
        RadioButtonView(theme: self.theme, id: 1, label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard", selectedID: self.$selectedID)
    }
}
```

# Spinner

# Switch

# Tag

# Badge

# Chip

# Label

# Text-View

# Modal

# Popover

# Progress-bar

# Slider

# Avatar

# Dropdown menu

# Rating
# Skeleton

# Bottom-sheet

# Snack bar / Toast

# DatePicker

# Divider

# NavigationBar

# SearchBar

# TopBar

# Image

# ComboBox


