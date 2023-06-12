
# Avatar

# Badge
A badge is a visual indicator for numeric values such as tallies and scores.

## Usage
Badge is available both in UIKit and SwiftUI. There are `BadgeUIView` and `BadgeView`. 

### BadgeUIView
**Parameters**:
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `badgeType`: property of `BadgeIntentType`. There are different intent types available, such as: `alert`, `danger`, `info`, `neutral`, `primary`, `secondary`, `success`. Colors for badge are set based on these types.
* `badgeSize`: `.normal` by default. Also `.small` is available.
* `value`: `Int?` value that would be shown on the Badge. Pass `nil` to show empty circle.
* `format`: `BadgeFormat` property that determines text appearance. Available formats are: 
    * `.default` — simple number is shown
    * `.overflowCounter(maxValue:)` — define max value of the badge and everything that is more than `maxValue`, would be shown as `maxValue+`.
    * `custom(formatter:)` - you can define your own behaviour by implementing `formatter` that conforming to `BadgeFormatting` protocol with `func formatText(for: Int?) -> String`.
* `isBadgeOutlined`: Boolean property that determines should border be shown or not. `true` by default.

**Modifiers**:
To update Badge there are several functions available:
* `setBadgeType(BadgeIntentType)` — updates intent type.
* `setBadgeOutlineEnabled(Bool)` - updates outline state.
* `setBadgeValue(Int?)` — updates value.
* `setBadgeFormat(BadgeFormat)` — updates format.
* `setBadgeSize(BadgeSize)` — updates size.
* `setBadgeTheme(Theme)` — updates theme that is currently in use.

### BadgeView
**Parameters**:
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `badgeType`: Badge intent type.
* `value`: `Int?` value that would be shown on the Badge. Pass `nil` to show empty circle.

**Modifiers**:
`BadgeView` view has `badgeFormat` and `isBadgeOutlined` set by default to `.default` and `true`. 
There are modifiers for Badge:
* `.outlined(Bool) -> Self` where `Self` is `BadgeView`: updates outline state. 
* `.size(BadgeSize) -> Self` where `Self` is `BadgeView`: updates size.
* `.format(BadgeFormat) -> Self` where `Self` is `BadgeView`: updates format.
* `.theme(SparkTheme) -> Self` where `Self` is `BadgeView`: updates theme.
* `.value(Int?) -> Self` where `Self` is `BadgeView`: updates value.

## Examples
### BadgeUIView

```
let badgeView = BadgeUIView(
                theme: self.theme,
                badgeType: .primary,
                badgeSize: .normal,
                value: 22,
                format: .overflowCounter(maxValue: 20)
            )

let containerView = UIView()
containerView.translatesAutoresizingMaskIntoConstraints = false
let label = UILabel()
label.translatesAutoresizingMaskIntoConstraints = false
label.text = "Messages"

containerView.addSubview(label)
containerView.addSubview(badgeView)
NSLayoutConstraint.activate([
    label.leadingAnchor.constraint(greaterThanOrEqualTo: containerView.leadingAnchor),
    label.topAnchor.constraint(equalTo: containerView.topAnchor),
    label.bottomAnchor.constraint(equalTo: containerView.bottomAnchor),
    badgeView.leadingAnchor.constraint(equalTo: label.trailingAnchor, constant: 5),
    badgeView.centerYAnchor.constraint(equalTo: label.centerYAnchor, constant: 0)
])
```

### BadgeView

```
@State var badgeValue: Int? = 3
@State var badgeIsOutlined: Bool = true
@State var badgeFormat: BadgeFormat = .overflowCounter(maxValue: 10)

var body: some View {
    HStack {
        Text("Messages")
        BadgeView(
            theme: self.theme,
            badgeType: .primary,
            value: badgeValue
        )
        .format(badgeFormat)
        .outlined(badgeIsOutlined)
    }
}
```

# Bottom-sheet

# Button
Buttons are clickable elements used to trigger actions

## Usage
Button is available in UIKit only for now. 

### ButtonUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `text`: The button text.
* `icon`: The button icon. `.none` by default.
* `state`: The control state controls whether the button is enabled or disabled.
* `variant`: Button variant sets the styling of the button.
* `intentColor`: Button variant sets the intent and colors of the button.

## Example

```
let button = ButtonUIView(
   theme: theme,
   text: "Tap Me",
   icon: .trailing(icon: UIImage(systemName: "trash")!),
   state: .enabled,
   variant: .filled,
   intentColor: intent
)
view.addSubview(button)
button.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor, constant: 16).isActive = true
button.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor, constant: -16).isActive = true
button.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor).isActive = true
button.bottomAnchor.constraint(lessThanOrEqualTo: view.safeAreaLayoutGuide.bottomAnchor).isActive = true
```

There's a `ButtonUIViewDelegate` with optional functions to recieve tap and touch events:
* `buttonWasTapped(ButtonUIView:)` - This is equivalent to receiving `button(button, didReceive: .touchUpInside)`.
* `button(ButtonUIView:, didRecieve: ButtonTouchEvent)` - event is called when button recieves any of `ButtonTouchEvent`. 
**Important note**: `buttonWasTapped()` is called as well.

# Checkbox
The checkbox component is comprised of a box and label. If there is a group of checkboxes, a group label can be added.

## Usage
Checkboxes are available both in UIKit and SwiftUI. For standalone usage there are `CheckboxUIView` and `CheckboxView`. For group usage - `CheckboxUIGroupView` and `CheckboxGroupView`.

### CheckboxUIView/CheckboxView
Checkbox has customisable parameters in initialization:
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

## Examples
### CheckboxUIGroupView

```
private var checkboxGroupLayout: CheckboxGroupLayout = .vertical

private var items: [any CheckboxGroupItemProtocol] = [
    CheckboxGroupItem(title: "Entry", id: "1", selectionState: .selected, state: .error(message: "An unknown error occured.")),
    CheckboxGroupItem(title: "Entry 2", id: "2", selectionState: .unselected),
    CheckboxGroupItem(title: "Entry 3", id: "3", selectionState: .unselected),
    CheckboxGroupItem(title: "Entry 4", id: "4", selectionState: .unselected, state: .success(message: "Great!")),
    CheckboxGroupItem(title: "Entry 5", id: "5", selectionState: .unselected, state: .disabled),
    CheckboxGroupItem(title: "Entry 6", id: "6", selectionState: .unselected),
    CheckboxGroupItem(title: "Entry 7", id: "7", selectionState: .unselected),
    CheckboxGroupItem(title: "Entry 8", id: "8", selectionState: .unselected)
] {
    didSet {
        self.updateSelection()
    }
}

let groupView = CheckboxGroupUIView(
    checkedImage: checkedImage,
    items: .init(
        get: { [weak self] in
            self?.items ?? []
        },
        set: { [weak self] in
            self?.items = $0
        }
    ),
    layout: self.checkboxGroupLayout,
    checkboxPosition: .left,
    theme: theme,
    accessibilityIdentifierPrefix: "abc"
)
groupView.translatesAutoresizingMaskIntoConstraints = false

view.addSubview(groupView)

let spacing: CGFloat = self.checkboxGroupLayout == .vertical ? 0 : 16

groupView.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor, constant: spacing).isActive = true
groupView.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor).isActive = true
groupView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 8).isActive = true
groupView.bottomAnchor.constraint(lessThanOrEqualTo: view.safeAreaLayoutGuide.bottomAnchor).isActive = true
```

### CheckboxGroupView

```
let position: CheckboxPosition
@State private var items: [any CheckboxGroupItemProtocol] = [
     CheckboxGroupItem(title: "Apple", id: "1", selectionState: .selected, state: .error(message: "An unknown error occured.")),
     CheckboxGroupItem(title: "Cake", id: "2", selectionState: .indeterminate),
     CheckboxGroupItem(title: "Fish", id: "3", selectionState: .unselected),
     CheckboxGroupItem(title: "Fruit", id: "4", selectionState: .unselected, state: .success(message: "Great!")),
     CheckboxGroupItem(title: "Vegetables", id: "5", selectionState: .unselected, state: .disabled)
]

var body: some View {
    HStack {
        let checkedImage = UIImage(systemName: "checkmark")!.withRenderingMode(.alwaysTemplate)

        CheckboxGroupView(
            checkedImage: checkedImage,
            items: $items,
            checkboxPosition: self.position,
            theme: self.theme,
            accessibilityIdentifierPrefix: "group"
        )
        Spacer()
    }
    .padding()
}
```

### CheckboxUIView

```
private var checkBoxSelectionState: CheckboxSelectionState = .unselected
let checkedImage = UIImage(systemName: "checkmark")!.withRenderingMode(.alwaysTemplate)

let checkbox = CheckboxUIView(
    theme: theme,
    text: "Test",
    checkedImage: checkedImage,
    state: .enabled,
    selectionState: .init(
        get: { [weak self] in
            return self?.checkBoxSelectionState ?? .indeterminate
        },
        set: { [weak self] in
            self?.checkBoxSelectionState = $0
        }
    ),
    checkboxPosition: .left
)
checkbox.accessibilityIdentifier = "abcCheckbox"
checkbox.translatesAutoresizingMaskIntoConstraints = false
view.addSubview(checkbox)

checkbox.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor).isActive = true
checkbox.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor).isActive = true
checkbox.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor).isActive = true
checkbox.bottomAnchor.constraint(lessThanOrEqualTo: view.safeAreaLayoutGuide.bottomAnchor).isActive = true
```

### CheckboxView

```
@State private var selection: CheckboxSelectionState = .selected

var body: some View {
    VStack {
        Text("Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard")
        CheckboxView(
            text: "Do you agree?", 
            checkedImage: checkedImage, 
            checkboxPosition: .left,
            theme: self.theme,
            state: .enabled, 
            selectionState: $selection
        )
    }
}
```

# Chip
Chips help users quickly recognize an important information that has been entered by them, trigger actions, make selections, or filter content.

## Usage
Chip is available in UIKit only for now. 

### ChipUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intentColor`: The intent of the chip, e.g. primary, secondary
* `variant`: The chip variant, e.g. outlined, filled.
* `text`: The text label.
* `iconImage`: An icon used in chip.

**Note**: you can use Chip with text and/or icon.

## Examples
### ChipUIView

```
let chip: ChipUIView = .init(
   theme: theme,
   intentColor: intent,
   variant: variant,
   label: "Only label"
)
chip.action = {}

view.addSubview(chip)
chip.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20).isActive = true
chip.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20).isActive = true
chip.topAnchor.constraint(equalTo: view.topAnchor).isActive = true
chip.bottomAnchor.constraint(lessThanOrEqualTo: view.bottomAnchor).isActive = true
```

### ChipUIView with component
Chip has an optional action. If the action is given, the Chip will act like a button and have a pressed state.
Component is also optional and not required for action to work.

```
let icon = UIImage(imageLiteralResourceName: "alert")

let chip = ChipUIView(theme: theme,
              intentColor: .primary,
              variant: .filled,
                  label: "Not selected",
                  iconImage: icon)
let component = UIImageView(image: UIImage.strokedCheckmark)

var selected = false
chip.action = {
    selected.toggle()
    if selected {
        chip.text = "Selected"
        chip.component = component
        chip.variant = .tinted
    } else {
        chip.component = nil
        chip.text = "Not selected"
        chip.variant = .filled
    }
}

view.addSubview(chip)
chip.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20).isActive = true
chip.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20).isActive = true
chip.topAnchor.constraint(equalTo: view.topAnchor).isActive = true
chip.bottomAnchor.constraint(lessThanOrEqualTo: view.bottomAnchor).isActive = true
```

# ComboBox

# DatePicker

# Divider

# Dropdown menu

# Icon Button

# Image

# Label

# Modal

# NavigationBar

# Popover

# Progress-bar

# Radio-button
Component used when only one choice may be selected in a series of options.

## Usage
Radio buttons are available both in UIKit and SwiftUI. For standalone usage there are `RadioButtonUIView` and `RadioButtonView`. For grouped usage - `RadioButtonUIGroupView` and `RadioButtonGroupView`.

### RadioButtonUIView/RadioButtonView
Radio button has customisable parameters in initialization:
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

## Examples
### RadioButtonUIGroupView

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

### RadioButtonGroupView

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

### RadioButtonUIView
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

### RadioButtonView

```
@State var selectedID: Int = 1

var body: some View {
    VStack {
        RadioButtonView(theme: self.theme, id: 1, label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard", selectedID: self.$selectedID)
    }
}
```

# Rating

# SearchBar

# Skeleton

# Slider

# Snack bar / Toast

# Spinner

# Switch

# Tag
Tags are used to label content and help users quickly recognize info about them: Categories, Status... Can be applied with different colors and designs that are associated with a content due to its characteristics: new content, unvisited content, featured content... Users can’t interact with Tags.

## Usage
Tag is available both in UIKit and SwiftUI. 

### TagUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intentColor`: The intent of the tag, e.g. primary, secondary
* `variant`: The tag variant, e.g. `outlined`, `filled`, `tinted`.
* `iconImage`: An icon used in tag.
* `text`: The text of the tag.

**Note**: you can use Tag with text and/or icon. But one of these properties is a must have!

### TagView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)

Default values:
* `intentColor`: `.primary`.
* `variant`: `.filled`.
* `iconImage`: `nil`.
* `text`: `nil`.

Modifiers:
* `.intentColor(TagIntentColor) -> Self`.
* `.variant(TagVariant) -> Self`.
* `.text(String?) -> Self`.
* `.iconImage(Image?) -> Self`.
* `.accessibility(String, String? = nil) -> some View`: first parameter is the accessibility identifier. Second -- is the label identifier. If value is nil and text is set, the label identifier will be the text value. Returns current Tag view.

**Note**: You must use the Modifier to add at least iconImage or/and text.

## Examples
### TagUIView

```
let iconImage = UIImage(named: "tag_image") ?? UIImage()

// Tag with both icon and text
let fullTagView = TagUIView(
    theme: self.theme,
    intentColor: .alert,
    variant: .tinted,
    iconImage: iconImage,
    text: self.itemViewModel.text
)

// Tag with icon only
let iconTagView = TagUIView(
    theme: self.theme,
    intentColor: .danger,
    variant: .filled,
    iconImage: iconImage
)

// Tag with text only
let textTagView = TagUIView(
    theme: self.theme,
    intentColor: .info,
    variant: .outlined,
    text: "Tag with text only"
)
```

### TagView

```
TagView(theme: self.theme)
    .intentColor(.neutral)
    .variant(.tinted)
    .iconImage(Image("checkbox"))
    .text("Tag with text only")
    .accessibility(identifier: "MyTag0",
                   label: "It's my first tag")

TagView(theme: self.theme)
    .intentColor(.secondary)
    .variant(.filled)
    .iconImage(Image("checkbox"))
    .accessibility(identifier: "MyTag1",
                   label: "It's my second tag")

TagView(theme: self.theme)
    .intentColor(.success)
    .variant(.outlined)
    .text("It's my third tag")
    .accessibility(identifier: "MyTag2",
                   label: nil)
```

# Text-View

# TopBar
