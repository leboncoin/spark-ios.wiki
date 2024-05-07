
# Avatar

# Badge
A badge is a visual indicator for numeric values such as tallies and scores.

## Specifications
The badge specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/8711ec-badge).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/badge_anatomy.png)

## Usage
Badge is available both in UIKit and SwiftUI. There are `BadgeUIView` and `BadgeView`. 

### BadgeUIView
**Parameters**:
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: property of `BadgeIntentType`. There are different intent types available, such as: `alert`, `danger`, `info`, `neutral`, `main`, `support`, `success`, `accent`, and `basic`. Colors for badge are set based on these types.
* `size`: `.normal` by default. Also `.small` is available.
* `value`: `Int?` value that would be shown on the Badge. Pass `nil` to show empty circle.
* `format`: `BadgeFormat` property that determines text appearance. Available formats are: 
    * `.default` — simple number is shown
    * `.overflowCounter(maxValue:)` — define max value of the badge and everything that is more than `maxValue`, would be shown as `maxValue+`.
    * `custom(formatter:)` - you can define your own behaviour by implementing `formatter` that conforming to `BadgeFormatting` protocol with `func formatText(for: Int?) -> String`.
* `isBorderVisible`: Boolean property that determines should border be shown or not. `true` by default.

**Modifiers**:
To update Badge there are several functions available:
* `setIntent(BadgeIntentType)` — updates intent type.
* `setBorderVisible(Bool)` - updates outline state.
* `setValue(Int?)` — updates value.
* `setFormat(BadgeFormat)` — updates format.
* `setSize(BadgeSize)` — updates size.
* `setTheme(Theme)` — updates theme that is currently in use.

### BadgeView
**Parameters**:
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: Badge intent type.
* `value`: `Int?` value that would be shown on the Badge. Pass `nil` to show empty circle.

**Modifiers**:
`BadgeView` view has `format` and `isBorderVisible` set by default to `.default` and `true`. 
There are modifiers for Badge:
* `.borderVisible(Bool) -> Self` where `Self` is `BadgeView`: updates outline state. 
* `.size(BadgeSize) -> Self` where `Self` is `BadgeView`: updates size.
* `.format(BadgeFormat) -> Self` where `Self` is `BadgeView`: updates format.
* `.theme(SparkTheme) -> Self` where `Self` is `BadgeView`: updates theme.
* `.value(Int?) -> Self` where `Self` is `BadgeView`: updates value.

## Examples
### BadgeUIView

```swift
let badgeView = BadgeUIView(
    theme: self.theme,
    intent: .main,
    size: .normal,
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

```swift
@State var badgeValue: Int? = 3
@State var isBorderVisible: Bool = true
@State var format: BadgeFormat = .overflowCounter(maxValue: 10)

var body: some View {
    HStack {
        Text("Messages")
        BadgeView(
            theme: self.theme,
            intent: .main,
            value: badgeValue
        )
        .format(format)
        .borderVisible(isBorderVisible)
    }
}
```

# Bottom-sheet

# Button
Buttons are clickable elements used to trigger actions

## Specifications

The button specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/34b742-button).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/button_anatomy.png)

## Usage

Button is available both in UIKit and SwiftUI.

### UIKit

### Usage

#### Subviews

* `imageView`: The image view of the button.
* `titleLabel`: The title label of the button.

#### Properties

* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The button intent, e.g. main, support.
* `variant`: The button variant, e.g. filled, tinted.
* `size`: The button size, e.g. medium, large.
* `shape`: The button shape, e.g. pill, rounded.
* `alignment`: The button content alignment, e.g. leadingImage, trailingImage.
* `isEnabled`: A Boolean value indicating whether the button is in the enabled state.
* `isSelected`:A Boolean value indicating whether the button is in the selected state.
* `isHighlighted`: A Boolean value indicating whether the button draws a highlight.
* `isAnimated`: Button modifications should be animated or not. **True** by default.

#### Published Properties

* `tapPublisher`: The tap publisher. Alternatively, you can **action** or **target**.
* `touchCancelPublisher`: Publishes when a touch was cancelled (e.g. by the system).
* `touchUpOutsidePublisher`: Publishes when a touch was started but the touch ended outside of the button view bounds.
* `touchDownPublisher`: Publishes instantly when the button is touched down. **Warning**: This should not trigger a user action and should only be used for things like tracking.

#### Initialization

There is one possibility to initialize the button.

```swift
let button = ButtonUIView(
    theme: theme,
    intent: .main,
    variant: .filled,
    size: .medium,
    shape: .rounded,
    alignment: .leadingIcon
)
```

#### Getter / Setter

There is the possibilty to **get** and **set** **image**, **title** and **attributedTitle** for a states. 

All theses properties are optional.

- image: 
```swift
let button = ButtonUIView(...)

// Set image for state
button.setImage(UIImage(), for: .touchUpInside)

// Get the image for state
let image = button.image(for: .touchUpInside)
```

- title: 
```swift
let button = ButtonUIView(...)

// Set title for state
button.setTitle("Text", for: .touchUpInside)

// Get the title for state
let image = button.title(for: .touchUpInside)
```


- attributedTitle: 
```swift
let button = ButtonUIView(...)

// Set attributedTitle for state
button.setAttributedTitle(NSAttributedString(string: "Text"), for: .touchUpInside)

// Get the attributedTitle for state
let image = button.attributedTitle(for: .touchUpInside)
```

#### States

Because the button inherits from the **UIControl**, you can set and get theses properties: 
- **isEnabled**
- **isSelected**
- **isHighlighted**

#### Actions

Because the button inherits from the **UIControl**, you can **add** and **remove** **actions** and/or **target** for a states.

- actions: 
```swift
let button = ButtonUIView(...)

let action: UIAction = .init(handler: { _ in }
// Add action for state
self.buttonView.addAction(
    action, 
    for: .touchUpInside
)
// Remove action for state
self.buttonView.addAction(
    action, 
    for: .touchUpInside
)
```
- targets:
```swift
let button = ButtonUIView(...)

let action: UIAction = .init(handler: { _ in }
// Add target for state
self.buttonView.addTarget(
    self, 
    action: #selector(self.touchUpInsideTarget), 
    for: .touchUpInside
)
// Remove target for state
self.buttonView.removeTarget(
    self, 
    action: #selector(self.touchUpInsideTarget), 
    for: .touchUpInside
)

@objc func touchUpInsideTarget() {
   //...
}
``` 

It also possible to receive action from **publisher** presented above.

### SwiftUI

#### Initialization

There is only one possibility to initialize the button.

```swift
let textLink = ButtonView(
    theme: theme,
    intent: .main,
    variant: .filled,
    size: .medium,
    shape: .rounded,
    alignment: .leadingIcon
    action: {
        print("My button is tapped !")
    }
)
```

#### Modifier

To update Button there are several functions available:
- Set the max width and the alignment of the button.
```swift
func frame(maxWidth: CGFloat? = nil, alignment: Alignment = .center) -> ButtonView
```
*Note: Please use this method instead of the native one.*

- Set the image of the button for a state.
```swift
func image(_ image: Image?, for state: ControlState) -> ButtonView
```

- Set the title of the button for a state.
```swift
func title(_ title: String?, for state: ControlState) -> ButtonView
```

- Set the attributedTitle of the button for a state.
```swift
func attributedTitle(_ attributedTitle: AttributedString?, for state: ControlState) -> ButtonView
```

- Set the button to disabled.
```swift
func disabled(_ isDisabled: Bool) -> ButtonView
```

- Set the button to selected.
```swift
func selected(_ isSelected: Bool) -> ButtonView
```

# Checkbox
The checkbox component is comprised of a box and label. If there is a group of checkboxes, a group label can be added.

## Specifications
The checkbox specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/76f5a8-checkbox).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/checkbox_anatomy.png)

## Usage
Checkboxes are available both in UIKit and SwiftUI. For standalone usage there are `CheckboxUIView` and `CheckboxView`. For group usage - `CheckboxUIGroupView` and `CheckboxGroupView`.

## CheckboxView SwiftUI
The SwiftUI component of the checkbox.

### CheckboxView Initializer
Checkbox has customizable parameters in initialization:
* `text`: The checkbox text.
* `checkedImage: Image`: The tick-checkbox image for checked-state.
* `alignment`: Positions the checkbox on the leading or trailing edge of the view.
* `theme`: The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The current intent of component.`.main` by default.
* `isEnabled`: The parameter describes whether the checkbox is enabled or disabled. `true` by default.
* `selectionState`: `CheckboxSelectionState` is either selected, unselected or indeterminate.

## CheckboxUIView UIKit
The UIKit component of the checkbox.

### CheckboxUIView Initializer
Checkbox has customizable parameters in initialization:
* `theme`: The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The current intent of component.`.main` by default.
* `text: String`: The checkbox text.
* `attributedText: NSAttributedString`. An alternative attributed text to the plain text label of the checkbox.
* `checkedImage: UIImage`: The tick-checkbox image for checked-state.
* `isEnabled: Bool`: The control state describes whether the checkbox is enabled or disabled.`true` by default.
* `selectionState: CheckboxSelectionState`: `CheckboxSelectionState` is either selected, unselected or indeterminate.
* `alignment: CheckboxAlignment`: Positions the checkbox on the leading or trailing edge of the view.

### CheckboxUIView Properties
* `delegate: CheckboxUIViewDelegate`? An optional delegate which may be set to be notified of changes to the checkbox. The delegate may be used as an alternative to the publisher to be informed of state changes. 
* `publisher: some Publisher<CheckboxSelectionState, Never>` All state changes to the checkbox will be published to the publisher. The publisher is an alternative to the delegate to be informed of state changes.
* `text: String?` The label displayed to the checkbox.
* `attributedText: NSAttributedString?` As an alternative to the text, an attributed text may be used for the label
* `checkedImage: UIImage`: The tick-checkbox image for checked-state.
* `selectionState: CheckboxSelectionState`. The current selection state of the checkbox.
* `theme: Theme`. The current theme.
* `intent`: The current intent.
* `alignment: CheckboxAlignment`: Positions the checkbox on the leading or trailing edge of the view.
* `isEnabled: Bool`. The control state of the checkbox (e.g. `true` or `false`).

# Checkbox Group

## CheckboxGroupView SwiftUI
A SwiftUI implementation of the check box group

### CheckboxGroupView Initialization
Group view has the following parameters:
* `title`: An optional group title displayed on top of the checkbox group.
* `checkedImage: Image`: The tick-checkbox image for checked-state.
* `items`: An array containing of multiple `CheckboxGroupItemProtocol`. Each array item is used to render a single checkbox.
* `layout`: The layout of the group can be horizontal or vertical.
* `alignment`: The checkbox is positioned on the leading or trailing edge of the view.
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The current intent of component.`.main` by default.
* `accessibilityIdentifierPrefix`: All checkbox-views are prefixed by this identifier followed by the `CheckboxGroupItemProtocol`-identifier.

## CheckboxUIGroupView UIKit
A UIKit implementation of the check box group.
### CheckboxUIGroupView Initialization
Group view has the following parameters:
* `title`: An optional group title displayed on top of the checkbox group.
* `checkedImage: UIImage`: The tick-checkbox image for checked-state.
* `items`: An array containing of multiple `CheckboxGroupItemProtocol`. Each array item is used to render a single checkbox.
* `layout`: The layout of the group can be horizontal or vertical.
* `alignment`: The checkbox is positioned on the leading or trailing edge of the view.
* `theme`: The Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The current intent of component.`.main` by default.
* `accessibilityIdentifierPrefix`: All checkbox-views are prefixed by this identifier followed by the `CheckboxGroupItemProtocol`-identifier.

### CheckboxUIGroupView Properties
* `delegate: CheckboxGroupUIViewDelegate?` An optional delegate CheckboxGroupUIViewDelegate` which may be set to retrieve changes to the checkboxes. A delegate may be used instead of the publisher.
* `publisher: some Publisher<[any CheckboxGroupItemProtocol], Never>`. Changes to the checkbox group are published to the publisher. As an alternative to subscribing to the published changes, a delegate may be used.
* `title: String?`. An optional title of the checkbox group displayed on top of the group.
* `checkedImage: UIImage`: The tick-checkbox image for checked-state.
* `layout: CheckboxGroupLayout`. The layout of the checkbox 
* `alignment: CheckboxAlignment`. The checkbox is positioned on the leading or trailing edge of the view.
* `intent:` The current intent.

## Examples
### CheckboxUIGroupView

```swift

private var items: [any CheckboxGroupItemProtocol] = [
   CheckboxGroupItemDefault(title: Self.multilineText, id: "1", selectionState: .selected, isEnabled: false),
   CheckboxGroupItemDefault(title: Self.multilineText, id: "2", selectionState: .unselected, isEnabled: true),
   CheckboxGroupItemDefault(attributedTitle: Self.attributeText, id: "3", selectionState: .indeterminate, isEnabled: true)
]

let groupView = CheckboxGroupUIView(
    checkedImage: checkedImage,
    items: self.items,
    layout: .vertical,
    alignment: .left,
    theme: theme,
    intent: .main,
    accessibilityIdentifierPrefix: "abc"
)

view.addSubview(groupView)

groupView.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor).isActive = true
groupView.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor).isActive = true
groupView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor).isActive = true
groupView.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor).isActive = true

groupView.publisher.sink { [weak self] changedItems in
  // ...
}
.store(in: &self.subscriptions)
```
**CheckboxGroupUIViewDelegate**

    func checkboxGroup(_ checkboxGroup: SparkCore.CheckboxGroupUIView, didChangeSelection states: [any SparkCore.CheckboxGroupItemProtocol]) {
        states.enumerated().forEach { index, state in
            switch state.selectionState {
            case .selected:
                break
            case .indeterminate:
                break
            case .unselected:
                break
            }
        }
    }


### CheckboxGroupView

```swift
let position: CheckboxPosition
@State private var items: [any CheckboxGroupItemProtocol] = [
   CheckboxGroupItemDefault(title: Self.multilineText, id: "1", selectionState: .selected, isEnabled: false),
   CheckboxGroupItemDefault(title: Self.multilineText, id: "2", selectionState: .unselected, isEnabled: true),
   CheckboxGroupItemDefault(attributedTitle: Self.attributeText, id: "3", selectionState: .indeterminate, isEnabled: true)
]
@State private var isEnabled: CheckboxSelectionState = CheckboxSelectionState.selected
let checkedImage = UIImage(systemName: "checkmark")!.withRenderingMode(.alwaysTemplate)

var body: some View {
    CheckboxGroupView(
       checkedImage: checkedImage,
       items: $items,
       layout: .vertical,
       alignment: .left,
       theme: self.theme,
       intent: .main,
       accessibilityIdentifierPrefix: "group"
    )
    .disabled(self.isEnabled == .unselected)
}
```

### CheckboxUIView

```swift
private var checkBoxSelectionState: CheckboxSelectionState = .unselected
let checkedImage = UIImage(systemName: "checkmark")!.withRenderingMode(.alwaysTemplate)

let checkbox = CheckboxUIView(
    theme: theme,
    intent: .main,
    text: "Test",
    checkedImage: checkedImage,
    isEnabled: true,
    selectionState: self.checkBoxSelectionState ,
    alignment: .left
)
checkbox.accessibilityIdentifier = "abcCheckbox"
checkbox.translatesAutoresizingMaskIntoConstraints = false
view.addSubview(checkbox)

checkbox.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor).isActive = true
checkbox.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor).isActive = true
checkbox.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor).isActive = true
checkbox.bottomAnchor.constraint(lessThanOrEqualTo: view.safeAreaLayoutGuide.bottomAnchor).isActive = true

checkbox.publisher.sink { [weak self] changeState in
   // ...
}
.store(in: &self.subscriptions)
```

**CheckboxUIViewDelegate**

    func checkbox(_ checkbox: CheckboxUIView, didChangeSelection state: CheckboxSelectionState) {
       switch state.selectionState {
       case .selected:
           break
       case .indeterminate:
           break
       case .unselected:
           break
       }
    }

### CheckboxView

```swift
@State private var selection: CheckboxSelectionState = .selected

var body: some View {
    VStack {
        Text("Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard")

        CheckboxView(
            text: "Do you agree?", 
            checkedImage: checkedImage, 
            alignment: .left,
            theme: self.theme,
            intent: .main,
            selectionState: $selection
        )
        .disabled(self.isEnabled == .unselected)
    }

    // HStack Usage (There might be improvment here to get rid of .fixedSize() modifier)

    HStack {
        Text("Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard")

        CheckboxView(
            text: "Do you agree?", 
            checkedImage: checkedImage, 
            alignment: .left,
            theme: self.theme,
            intent: .main,
            selectionState: $selection
        )
        .disabled(self.isEnabled == .unselected)
        .fixedSize(horizontal: false, vertical: true)
    }
}
```

# Chip
Chips help users quickly recognize an important information that has been entered by them, trigger actions, make selections, or filter content.

## Specifications
The chip specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/17568d-chip).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/chip_anatomy.png)

## Usage
Chip is available in UIKit only for now. 

### ChipUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intentColor`: The intent of the chip, e.g. main, support
* `variant`: The chip variant, e.g. outlined, filled.
* `text`: The text label.
* `iconImage`: An icon used in chip.

**Note**: you can use Chip with text and/or icon.

## Examples
### ChipUIView

```swift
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

```swift
let icon = UIImage(imageLiteralResourceName: "alert")

let chip = ChipUIView(theme: theme,
              intentColor: .main,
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

# Icon
A small graphical representation that is used to visually represent an action or feature.

## Specifications
The icon specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/11373f-icon).

## Usage
Icon is available on UIKit and SwiftUI.

### IconUIView
Parameters:
* `iconImage`: The image to present.
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The intent of icon, e.g. alert, neutral
* `size`: The size of icon, e.g. small, large

### IconView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The intent of icon, e.g. alert, neutral
* `size`: The size of icon, e.g. small, large
* `iconImage`: The image to present.

## Examples
### IconUIView

```swift
let icon = IconUIView(
  iconImage: UIImage(systemName: "lock.circle"),
  theme: theme,
  intent: intent,
  size: .small
)

view.addSubview(icon)
NSLayoutConstraint.activate([
  icon.leadingAnchor.constraint(equalTo: view.leadingAnchor),
  icon.trailingAnchor.constraint(equalTo: view.trailingAnchor),
  icon.topAnchor.constraint(equalTo: view.topAnchor),
  icon.bottomAnchor.constraint(equalTo: view.bottomAnchor)
])
```

### IconView
```swift
var body: some View {
    IconView(
        theme: SparkTheme.shared,
        intent: self.intent,
        size: self.size,
        iconImage: Image("lock.circle")
    )
}
```

# FormField
A wrapper component which support UIControl components with label and helper message (Success/Info/Error management).

![image](https://github.com/adevinta/spark-ios/assets/139964419/01c958d7-bc55-4aa2-9153-cdb6270c0a02)

## Specifications
The formfield specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/590121-components).

## Usage
FormField is available on UIKit and SwiftUI.

### FormFieldUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `component`: The component (UIControl) is covered by formfield.
* `feedbackState`: The formfield feedback state. 'Default' or 'Error'.(There aren't design changes for Success and Info states. They will be managed with 'Default')
* `title`: An option string. The title is rendered above the component.
* `attributedTitle`: An option attributed string to change label of font or size.
* `description`: An option string. The title is rendered under the component.
* `attributedDescription`: An option attributed string to change helper message of font or size.
* `isTitleRequired`: A bool value to add asterisk character at the end of title for specifying required field.
* `isEnabled`: A bool value to change wrapped component enabled state
* `isSelected`: A bool value to change wrapped component selected state

### FormFieldView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `component`: The component (UIControl) is covered by formfield.
* `feedbackState`: The formfield feedback state. 'Default' or 'Error'.(There aren't design changes for Success and Info states. They will be managed with 'Default')
* `title`: An option string. The title is rendered above the component.
* `attributedTitle`: An option attributed string to change label of font or size.
* `description`: An option string. The title is rendered under the component.
* `attributedDescription`: An option attributed string to change helper message of font or size.
* `isTitleRequired`: A bool value to add asterisk character at the end of title for specifying required field.

## Examples
### FormFieldUIView

```swift
let component: UIControl = CheckboxUIView(
   theme: SparkTheme.shared,
   text: "Hello World",
   checkedImage: DemoIconography.shared.checkmark.uiImage,
   selectionState: .unselected,
   alignment: .left
)

let formfield = FormFieldUIView(
   theme: SparkTheme.shared,
   component: self.component,
   feedbackState: .default,
   title: "Agreement",
   description: "Your agreement is important to us."
)

view.addSubview(formfield)

NSLayoutConstraint.activate([
  formfield.leadingAnchor.constraint(equalTo: view.leadingAnchor),
  formfield.trailingAnchor.constraint(equalTo: view.trailingAnchor),
  formfield.topAnchor.constraint(equalTo: view.topAnchor),
  formfield.bottomAnchor.constraint(equalTo: view.bottomAnchor)
])
```

### FormFieldView
```swift
var component: some View {
   CheckboxView(
      text: "Hello World",
      checkedImage: DemoIconography.shared.checkmark.image,
      theme: SparkTheme.shared,
      intent: .success,
      selectionState: .constant(.selected)
   )
}

var body: some View {
    FormFieldView(
       theme: SparkTheme.shared,
       component: {
          self.component
       },
       feedbackState: .default,
       title: "Agreement",
       description: "Your agreement is important to us.",
       isTitleRequired: false
    )
   .disabled(false)
}
```

# Icon Button

Icon Buttons are clickable elements used to trigger actions

## Specifications

The icon button specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/2352e9-icon-button/t/557b39).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/iconbutton_anatomy.png)

## Usage

Icon Button is available both in UIKit and SwiftUI.

### UIKit

#### Subviews

* `imageView`: The image view of the icon button.

#### Properties

* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The icon button intent, e.g. main, support.
* `variant`: The icon button variant, e.g. filled, tinted.
* `size`: The icon button size, e.g. medium, large.
* `shape`: The icon button shape, e.g. pill, rounded.
* `isEnabled`: A Boolean value indicating whether the icon button is in the enabled state.
* `isSelected`:A Boolean value indicating whether the icon button is in the selected state.
* `isHighlighted`: A Boolean value indicating whether the icon button draws a highlight.
* `isAnimated`: icon button modifications should be animated or not. **True** by default.

#### Published Properties

* `tapPublisher`: The tap publisher. Alternatively, you can **action** or **target**.
* `touchCancelPublisher`: Publishes when a touch was cancelled (e.g. by the system).
* `touchUpOutsidePublisher`: Publishes when a touch was started but the touch ended outside of the icon button view bounds.
* `touchDownPublisher`: Publishes instantly when the icon button is touched down. **Warning**: This should not trigger a user action and should only be used for things like tracking.

#### Initialization

There is one possibility to initialize the icon button.

```swift
let iconButton = IconButtonUIView(
    theme: theme,
    intent: .main,
    variant: .filled,
    size: .medium,
    shape: .rounded
)
```

#### Getter / Setter

There is the possibilty to **get** and **set** **image** for a states. 

This propertiy is optional.

```swift
let iconButton = ButtonUIView(...)

// Set image for state
iconButton.setImage(UIImage(), for: .touchUpInside)

// Get the image for state
let image = iconButton.image(for: .touchUpInside)
```


#### States

Because the icon button inherits from the **UIControl**, you can set and get theses properties: 
- **isEnabled**
- **isSelected**
- **isHighlighted**

#### Actions

Because the icon button inherits from the **UIControl**, you can **add** and **remove** **actions** and/or **target** for a states.

- actions: 
```swift
let icon button = ButtonUIView(...)

let action: UIAction = .init(handler: { _ in }
// Add action for state
self.icon buttonView.addAction(
    action, 
    for: .touchUpInside
)
// Remove action for state
self.icon buttonView.addAction(
    action, 
    for: .touchUpInside
)
```
- targets:
```swift
let icon button = ButtonUIView(...)

let action: UIAction = .init(handler: { _ in }
// Add target for state
self.icon buttonView.addTarget(
    self, 
    action: #selector(self.touchUpInsideTarget), 
    for: .touchUpInside
)
// Remove target for state
self.icon buttonView.removeTarget(
    self, 
    action: #selector(self.touchUpInsideTarget), 
    for: .touchUpInside
)

@objc func touchUpInsideTarget() {
   //...
}
``` 

It also possible to receive action from **publisher** presented above.

### SwiftUI

#### Initialization

There is only one possibility to initialize the icon button.

```swift
let textLink = IconButtonView(
    theme: theme,
    intent: .main,
    variant: .filled,
    size: .medium,
    shape: .rounded,
    action: {
        print("My icon button is tapped !")
    }
)
```

#### Modifier

To update Button there are several functions available:

- Set the image of the icon button for a state.
```swift
func image(_ image: Image?, for state: ControlState) -> IconButtonView
```

- Set the icon button to disabled.
```swift
func disabled(_ isDisabled: Bool) -> IconButtonView
```

- Set the icon button to selected.
```swift
func selected(_ isSelected: Bool) -> IconButtonView
```

# Image

# Label

# Modal

# NavigationBar

# Popover

# Progress-bar

The progress bar component is used to display the length and your progression inside the process, or to express a waiting time. This waiting time can be either determinate or indeterminate.
- **Determinate progress bar**: We use this variant when the progress of a process is known.
- **Indeterminate progress bar**: We use this variant when the progress of a process is unknown.

## Specifications
The progress bar specifications on Zeroheight is [here](https://zeroheight.com/1186e1705/v/latest/p/89544a-progress-bar).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/progressbar_anatomy.png)

## Usage
Progress bar is available in SwiftUI.

### ProgressBarView

#### Progress Bar Single

Properties:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The progress bar intent, e.g. main, support.
* `shape`: The progress bar shape, e.g. rounded, square.
* `value`: The indicator value of the progress bar. Value **MUST** be into 0 (for 0 %) and 1 (for 100%).

#### Progress Bar Indeterminate

Properties:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The progress bar intent, e.g. main, support.
* `shape`: The progress bar shape, e.g. rounded, square.
* `isAnimating`: The progress bar is animating.

## Initialization

### SwiftUI

#### Progress Bar Single

```swift
// Initialize a new progress bar view.
ProgressBarView(
    theme: theme,
    intent: .main,
    shape: .square,
    value: 0.7,
)
```

#### Progress Bar Indeterminate

```swift
// Initialize a new progress bar indeterminate view.
ProgressBarIndeterminateView(
    theme: theme,
    intent: .main,
    shape: .square,
    isAnimating: true,
)
```

# Progress-Tracker
'A progress tracker component is a visual navigation element typically used to display progress or guide user through a multi-step process'. The progress tracker is similar to the UIPageControl in UIKit.
WIP

## Specifications 
The progress tracker specifications on Zeroheight are [here](https://spark.adevinta.com/1186e1705/p/549af2-progress-tracker).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/progress_tracker_anantomy.png)

## Usage
The Progress Tracker is available in UIKit and SwiftUI. It may be used as a control, or just as a visual element.
When used as a control, there are three types of interaction possibilities:
- Discrete: Only the item next to the current page indicator may be pressed, either in forward or backward direction. No page may be skipped. If of the next indicator is disabled, then it is not possible to navigate beyond this disabled indicator.
- Continuous: The interaction is very similar to the discrete interaction. The difference here is, that by dragging the finger across the component the following page will become selected.
- Independent: With this interaction, no restriction is placed on which page may be selected. 

In UIKit changes to the current page may be received by:
- subscribing to the `publisher`
- adding an action for `valueChanged`.

In SwiftUI, changes are received using a binding.

## Configuration
By default, the current page number is shown on the progress tracker indicator.
It is possible to set different images on the progress tracker indicators for different states:
- completed image, for pages that have been visited
- preferred indicator image is a default indicator image
- preferred current page indicator image is the indicator image shown on the current selected page
- set an image for a specific page
- set a current page indicator for a specific page.
Alternatively, to using icons for the indicator, a string of two characters may be used.
The indicator will show no content, if the size is small.

## UIKIT
### ProgressTrackerUIControl
The progress tracker has customizable parameters during initialization:

#### Initialization with labels
* `theme`: the general theme. The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming).
* `intent`: The intent defining the colors.
* `variant`: Tinted or outlined.
* `size`:  The size of the progress tracker indicators, (.small, .medium, .large). Default is `.medium`.
* `labels`: [String]. The (optional) labels show under the progress tracker indicator.
* `orientation`:  The layout orientation of the component,(.vertical, .horizontal). Default is .horizontal.

#### Initialization without labels
* `theme`: the general theme.
* `intent`: The intent defining the colors.
* `variant`: Tinted or outlined.
* `size`:  The size of the progress tracker indicators, (.small, .medium, .large). 
* `numberOfPages`: The number of progress tracker indicators to show.
* `orientation`:  The layout orientation of the component, (.vertical, .horizontal). Default is .horizontal.

## Modifiers

### Public variables
- `theme`: The general theme.
- `intent`: The intent defining the color.
- `orientation`: The orientation. There are two orientations, horizontal, which is the default, and vertical.
- `variant`: The coloring variant, tinted or outlined.
- `size`: The size of the indicator. Small indicator show now content.
- `isEnabled`:  Boolean to enable/disable the control.
- `showDefaultPageNumber`:  A boolean determining if the  page number should be shown on the indicator by default.
- `interactionState`: The type of interaction enabled for the Progress Tracker
- `numberOfPages`: The number of pages shown in the Progress Tracker
- `currentPageIndex`: The current page. This value represents the index of the current page.
- `allowsContinuousInteraction`: Enable continuous interaction on the progress tracker.

### Public functions

- `setIndicatorImage(_ image: UIImage?, forIndex index: Int)`: Set the indicator image at the specified index.
- `setCurrentPageIndicatorImage(_ image: UIImage?, forIndex index: Int)`:  This indicator image will be shown when the page is selected.
- `setAttributedLabel(_ attributedLabel: NSAttributedString?, forIndex index: Int)`: Set an attributed label aligned to the corresponding indicator. This will be below the indicator in a horizontal alignment and to the right of it in a vertical alignment. Setting an attributed label and label are mutually exclusive. Setting a label at the position of an attributed label will overwrite the attributed label.
- `getAttributedLabel(ofIndex index: Int) -> NSAttributedString?`: Returns the attributed label at the given index.
- `setLabel(_ label: String?, forIndex index: Int)`: Set a label at the corresponding index. This will overwrite an existing attributed label at the same position.
- `getLabel(forIndex index: Int) -> String?`: Returns the label aligned to the indicator at the given index.
- `setIndicatorLabel(_ label: String?, forIndex index: Int)`: Set a character on the indicator for the given index.
- `getIndicatorLabel(forIndex index: Int) -> String?`: Return the current indicator label at the given index.
- `setCompletedIndicatorImage(_ image: UIImage?)`: Set the indicator image of the already visited pages.
- `getCompletedIndicatorImage() -> UIImage?`: Return the indicator image of the pages already visited.
- `setIsEnabled(_ isEnabled: Bool, forIndex index: Int)`: Set the indicator at the given index as enabled/disabled.
- `setPreferredIndicatorImage(_ image: UIImage?)`:  Set the default preferred indicator image.
- `getPreferredIndicatorImage() -> UIImage?`: Return the default preferred indicator image.
- `setPreferredCurrentPageIndicatorImage(_ image: UIImage?)`: Set the default image for the current page indicator.
- `getPreferredCurrentPageIndicatorImage() -> UIImage?`: Return the default image for the current page indicator.

## SwiftUI

#### Initialization with labels
* `theme`: the general theme. The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming).
* `intent`: The intent defining the colors.
* `variant`: Tinted or outlined.
* `size`:  The size of the progress tracker indicators, (.small, .medium, .large). Default is `.medium`.
* `labels`: [String]. The (optional) labels show under the progress tracker indicator.
* `orientation`:  The layout orientation of the component,(.vertical, .horizontal). Default is .horizontal.
* `currentPageIndex`: Binding<Int>, the current page

#### Initialization without labels
* `theme`: the general theme.
* `intent`: The intent defining the colors.
* `variant`: Tinted or outlined.
* `size`:  The size of the progress tracker indicators, (.small, .medium, .large). 
* `numberOfPages`: The number of progress tracker indicators to show.
* `orientation`:  The layout orientation of the component, (.vertical, .horizontal). Default is .horizontal.
* `currentPageIndex`: Binding<Int>, the current page

## Modifiers

- `useFullWidth(_ fullWidth: Bool) -> ProgressTrackerView`:  If use full width is set to true, the horizontal view will try and scale as wide as possible. If it is not true, it will only use as little space as required.
- `indicatorImage(_ image: Image?, forIndex index: Int) -> ProgressTrackerView`: Set the indicator image at the specified index
- `currentPageIndicatorImage(_ image: Image?, forIndex index: Int) -> ProgressTrackerView`: Set the current indicator image at the given index. This indicator image will be shown when the page is selected.
- `attributedLabel(_ attributedLabel: AttributedString?, forIndex index: Int) -> ProgressTrackerView`: Set an attributed label aligned to the corresponding indicator. This will be below the indicator in a horizontal alignment and to the right of it in a vertical alignment. Setting an attributed label and label are mutually exclusive. Setting a label at the position of an attributed label will overwrite the attributed label.
- `label(_ label: String?, forIndex index: Int) -> ProgressTrackerView`: Set a label at the corresponding index. This will overwrite an existing attributed label at the same position.
`- indicatorLabel(_ label: String?, forIndex index: Int) -> ProgressTrackerView`: Set a string (max 2 characters) on the indicator for the given index.
- `completedIndicatorImage(_ image: Image?) -> ProgressTrackerView`: Set the indicator image of the already visited pages.
- `disable(_ isDisabled: Bool, forIndex index: Int) -> ProgressTrackerView`: Disable/Enable the indicator at given index.
- `preferredIndicatorImage(_ image: Image?) -> ProgressTrackerView`:  Set the default preferred indicator image.
- `preferredCurrentPageIndicatorImage(_ image: Image?) -> ProgressTrackerView`: Set the default image for the current page indicator.
- `showDefaultPageNumber(_ showPageNumber: Bool) -> ProgressTrackerView`:  Set if the default page number should be shown.
- `interactionState(_ interactionState: ProgressTrackerInteractionState) -> ProgressTrackerView`: Set the current interaction state

# Radio-button
Component used when only one choice may be selected in a series of options.

## Specifications
The radio button specifications on Zeroheight are [here](https://spark.adevinta.com/1186e1705/p/98058f-radio-button).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/radiobutton_anatomy.png)

## Usage
Radio buttons are available both in UIKit and SwiftUI. It is possible to create a standalone radio button with  `RadioButtonUIView` and `RadioButtonView`, but it is not advised since radio buttons really only have a value in a group. 
For grouped usage - `RadioButtonUIGroupView` and `RadioButtonGroupView`.

### RadioButtonUIView/RadioButtonView
Radio button has customizable parameters in initialization:
* `theme`: The current Spark-Theme. [You always can define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The intent used to define the colors.
* `id`: A unique ID identifying the value of the item
* `label`: A text describing the value
* `selectedID: Binding<ID>`: A binding to which the id of the radio button will be assigned when selected.
* `labelAlignment; RadioButtonLabelAlignment ` is either leading or trailing. `.trailing` by default

### RadioButtonUIView Properties
* `theme: Theme`. The general theme
* `intent: RatioButtonIntent`. The intent defining the colors.
* `isEnabled: Bool`. Enable/Disable the current item.
* `isSelected: Bool`. A bool with which the current item can be selected.
* `text: String`. THe label of the radio button.
* `attributedText: NSAttributedString`. The label of radio button 
* `labelAlignment: RadioButtonLabelAlignment`. The label position, leading of trailing of the toggle.
* `id`: Fetch the current id of the item.

### RadioButtonUIGroupView
Group view has the following parameters:
* `theme`: The theme defining colors and layout options.
* `title`: An option string. The title is rendered above the radio button items, if it is not empty.
* `selectedID`: a binding to the selected value.
* `items`: A list of `RadioButtonItem` — simple struct for defining radio buttons.

### RadioButtonUIGroupView Initialization 
Parameters:
* `theme: Theme`. The current theme.
* `intent: RadioButtonIntent`. The intent defining the colors.
* `selectedID: ID`. The current selected value of the radio button group.
* `items: [RadioButtonUIItem]`. A list which represents each item in the radio button group.
* `labelAlignment: RadioButtonLabelAlignment`. The position of the label in each radio button item according to the toggle. The default value is, that the label is to the `right` of the toggle (trailing).
* `groupLayout: RadioButtonGroupLayout`. The layout of the items within the group. These can be `horizontal` or `vertical`. The defalt is `vertical`.

### RadioButtonUIGroupView Properties
* `theme: Theme`. The current theme
* `intent: RadioButtonIntent`. The intent defining the colors of the radio buttons.
* `items: [RadioButtonUIItem<ID>]`. All the items `RadioButtonUIItem` of the radio button group
* `numberOfItems: Int`. The number of radio button items in the group.
* `radioButtonViews: [RadioButtonUIView]`. All radio button views (read only).
* `isEnabled: Bool`. A boolean with which the enabled state may be toggled.
* `title: String?`. An optional title of the radio button group
* `supplementaryText: String?`. An optional supplementary text of the radio button group rendered at the bottom of the group. This is NOT well defined for the states `enabled` and `disabled`.
* `selectedID: ID`. The current selected ID. 
* `labelAlignment: RadioButtonLabelAlignment`,  The label position according to the toggle, either `leading` or `trailing`. The default value is `trailing`. 
* `groupLayout: RadioButtonGroupLayout`. The group layout `RadioButtonGroupLayout` of the radio buttons, either `horizontal` or `vertical`. The default is `vertical`. 
* `delegate: (some RadioButtonUIGroupViewDelegate)?`. A delegate which can be set, to be notified of the changed selected item of the radio button. An alternative is to subscribe to the `publisher`.
* `publisher: some Publisher<ID, Never>.` A change of the selected item will be published. This is an alternative method to the `delegate` of being notified of changes to the selected item.
* `accessibilityIdentifier: String.` Set the accessibilityIdentifier. This identifier will be used as the accessibility identifier prefix of each radio button item, the suffix of that accessibility identifier being the index of the item within it's array.


## Examples
### RadioButtonUIGroupView

```swift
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
                        label: "4 Radio button / Accent",
                        state: .accent),
        RadioButtonItem(id: "5",
                        label: "5 Radio button / Basic",
                        state: .basic),
        RadioButtonItem(id: "6",
                        label: "6 Radio button / Error",
                        state: .error(message: "Error")),
        RadioButtonItem(id: "7",
                        label: "7 Radio button / Success",
                        state: .success(message: "Success")),
        RadioButtonItem(id: "8",
                        label: "8 Radio button / Warning",
                        state: .warning(message: "Warning")),
]

let groupView = RadioButtonUIGroupView(
            theme: self.theme,
            intent: .basic,
            selectedID: self.selectedId,
            items: self.radioButtonItems,
            labelAlignment: .trailing
        )

let stackView = UIStackView()
stackView.axis = .vertical
stackView.alignment = .leading
stackView.translatesAutoresizingMaskIntoConstraints = false
stackView.addArrangedSubview(groupView)
```

### RadioButtonGroupView

```swift
@State var selectedID: Int = 1
var body: some View {
    VStack {
        RadioButtonGroupView(
            theme: self.theme,
            intent: .basic,
            selectedID: self.$selectedID,
            items: [
                RadioButtonItem(id: 1,
                                label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard"),
                RadioButtonItem(id: 2,
                                label: "2 Radio button / Enabled",
                                state: .enabled),
                RadioButtonItem(id: 3,
                                label: "3 Radio button / Disabled",
                                state: .disabled),
                RadioButtonItem(id: 4,
                                label: "4 Radio button / Accent",
                                state: .accent),
                RadioButtonItem(id: 5,
                                label: "5 Radio button / Basic",
                                state: .basic),
                RadioButtonItem(id: 6,
                                label: "6 Radio button / Error",
                                state: .error(message: "Error")),
                RadioButtonItem(id: 7,
                                label: "7 Radio button / Success",
                                state: .success(message: "Success")),
                RadioButtonItem(id: 8,
                                label: "8 Radio button / Warning",
                                state: .warning(message: "Warning")),
            ])
    }
}
```

### RadioButtonUIView
```swift
var selectedIdValue: String = ""
var selectedId: Binding<String> = Binding<String>(
   get: {
       return self.selectedIdValue
   }
   set: {
       self.selectedIdValue = $0
   }
}

let radioButton = RadioButtonUIView(theme: self.theme, intent: .basic, id: "23", label: "Test Label", selectedID: self.selectedId)

let stackView = UIStackView()
stackView.axis = .vertical
stackView.alignment = .leading
stackView.translatesAutoresizingMaskIntoConstraints = false
stackView.addArrangedSubview(radioButton)
```

### RadioButtonView

```swift
@State var selectedID: Int = 1

var body: some View {
    VStack {
        RadioButtonView(theme: self.theme, intent: .basic, id: 1, label: "1 Lorem Ipsum is dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard", selectedID: self.$selectedID)
    }
}
```

# Rating Display
The rating display consist of either a one or five star rating. The star is configurable.

## Specifications
The rating specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/63e136-rating/b/51f5d8).

<img width="547" alt="Rating Display" src="https://github.com/adevinta/spark-ios/assets/128726463/717296a9-d3f0-4cb4-aeb5-0da26737aa40">

Both a single rating star and the rating display are configured using the same component. 

## RatingUIView / RatingView Initialization
Initialization Parameters
* `theme: Theme`. The current theme
* `intent: RatingIntent.` The current rating intent. (At the moment, there is just one).
* `count: RatingStarsCount`. The number of rating stars. The default is  = `.five`.
* `size: RatingDisplaySize`. The size of the rating starts. The default is  = `.medium`.
* `rating: CGFloat`. The current rating value. The default is = `0.0`. The rating value should be in the range [0...5]
* `fillMode: StarFillMode`. How the partial rating star is to be filled. The default is `.half`.
* `configuration: StarConfiguration`.  A configuration defining the appearance of the star. The default is `.default`.

# Rating Input
The Rating Input is a control for setting the rating. There is only one size for the rating input, and five stars are always shown. It is not possible to remove a rating, or more precisely to set the value to 0, only programmatically. With the rating input, only whole numbers in the range between [1...5] can be entered.

In SwiftUI the changes will be bound to a binding which is passed in at initialization.
In UIKit the changes may be retrieved by 1) subscribing to the publisher, 2) adding a value changed target action, 3) adding a delegate.

## Initialization SwiftUI
* `theme: Theme`. The current theme.
* `intent: RatingIntent`. The intent defining the colors. (Currently there is only one intent `main`).
* `rating: Binding<CGFloat>`. A binding for setting the rating value. The set values will be whole numbers in the range [1...5].
* `configuration: StarConfiguration`. A configuration of the shape of the star. This has a default value `.default`.

## Initialization 
* `theme: Theme`. The current theme.
* `intent: RatingIntent`. The intent defining the colors. (Currently there is only one intent `main`).
* `rating: CGFloat`. The current rating. This will only be rendered as a whole number rating.
* `configuration: StarConfiguration`. A configuration of the shape of the star. This has a default value `.default`.

# Spinner

# SearchBar

# Skeleton

# Slider
A slider is an interactive component that allows users to set values by moving a handle within a defined range.

## Specifications
The slider specifications on Zeroheight are [here](https://zeroheight.com/1186e1705/v/latest/p/25cceb-slider/b/03f6fc).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/slider_anatomy.png)

## Usage
Both UIKit and SwiftUI sliders are generic and can be created with any type that conforms to: 
* V: [BinaryFloatingPoint](https://developer.apple.com/documentation/swift/binaryfloatingpoint)
* V.Stride: BinaryFloatingPoint

Quick list of examples: `Float`, `CGFloat`, `Double`

### Properties
* `theme`: The slider's current theme
* `shape`: The slider's current shape (`square` or `rounded`)
* `intent`: The slider's current intent
* `value`: The slider’s current value
* `range` (UIKit) / `bounds` (SwiftUI): The bounds of the slider
* `step`: The distance between each valid value

### UIKit: SliderUIControl
```swift
let slider: SliderUIControl<Float> = SliderUIControl(
    theme: theme,
    shape: .rounded,
    intent: .basic
)
```

### SwiftUI: Slider
```swift
@State let value: Float
...
let slider = Slider(
    theme: theme,
    shape: .rounded,
    intent: .support,
    value: $value,
    in: 0...0.4, // Default value `0...1`
    onEditingChanged: { isEditing in // Default value `{ _ in }`
        // TODO
    })
)
```
or
```swift
@State let value: Float
...
let slider = Slider(
    theme: theme,
    shape: .square,
    intent: .main,
    value: $value,
    in: 0...10, // Default value `0...1`
    step: 2.5, // Default value `1`
    onEditingChanged: { isEditing in // Default value `{ _ in }`
        // TODO
    })
)
```

# Snack bar / Toast

# Spinner
The spinner is an indeterminate animated semi circle which can have two distinct sizes.
The spinner has both an implementation for UIKit and SwiftUI.

## Specifications
The spinner specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/7651da-spinner).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/spinner_anatomy.png)

## SpinnerView/SpinnerUIView Initialization
Initialization Parameters
* `theme: Theme` The general theme.
* `intent: SpinnerIntent`. The intent defining the color of the spinner. The default value is `main`.
* `spinnerSize: SpinnerSize`. The size of the spinner. The default value is `small`. 

## SpinnerUIView Public Properties
* `theme: Theme` The general theme.
* `intent: SpinnerIntent`. The intent defining the color of the spinner. The default value is `main`.
* `spinnerSize: SpinnerSize`. The size of the spinner. The default value is `small`. 

## SpinnerView Public Modifiers
* `spinnerSize(_ spinnerSize: SpinnerSize)`. Change the spinner size of the view
* `intent(_ intent: SpinnerIntent)`. Change the intent of the view.


# Switch
Component used when a simple choice (true/false) is needed in form.

## Specifications
The switch specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/58a2c6-switch).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/switch_anatomy.png)

## Usage
Switch is available both in UIKit and SwiftUI.

### SwitchUIView
Properties:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `isOn`: The switch value. True if the switch is on, false if not.
* `alignment`: The switch content alignment, e.g. left (means switch on the left, text on the right), right (means switch on the right, text on the left).
* `intent`: The switch intent, e.g. main, support.
* `isEnabled`: The switch state: enabled or not.
* `images`: The optional switch images (composed of *on* and *off* state images).
* `text`: The optional switch text.
* `attributedText`: The optional switch attributed text.
* `delegate`: The delegate used to notify about some changed on switch.

Published Properties:
* `isOnChangedPublisher`: The publisher used to notify when isOn value changed on switch.

### SwitchView
Properties:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `isOn`: The switch value. True if the switch is on, false if not. It is a binding property.
* `alignment`: The switch content alignment, e.g. left (means switch on the left, text on the right), right (means switch on the right, text on the left).
* `intent`: The switch intent, e.g. main, support.
* `images`: The optional switch images (composed of *on* and *off* state images).
* `text`: The optional switch text.
* `attributedText`: The optional switch attributed text.
* `disabled`: The switch is disabled or not.

Default values:
* `images`: `nil`
* `text`: `nil`
* `attributedText`: `nil`

Modifiers:
* `.images(SwitchImages?) -> Self`
* `.text(String?) -> Self`
* `.attributedText(AttributedString?) -> Self`
* `.disabled(Bool) -> Self`

## Initialization

### UIKit

There are four possibilities to initialize the switch.

```swift
// Initialize a new switch view without images and with text.
let switch = SwitchUIView(
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true,
    text: "My Switch"
)
```

```swift
// Initialize a new switch view without images and with attributedText.
let switch = SwitchUIView(
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true,
    attributedText: NSAttributedString(string: "My switch")
)
```

```swift
// Initialize a new switch view with images and without text and attributedText.
let switch = SwitchUIView(
    isEnabled: true
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true,
    images: SwitchUIImages(
        on: UIImage(systemName: "on"), 
        off: UIImage(systemName: "off")
    )
)
```

```swift
// Initialize a new switch view with images and text.
let switch = SwitchUIView(
    isEnabled: true
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true,
    images: SwitchUIImages(
        on: UIImage(systemName: "on"), 
        off: UIImage(systemName: "off")
    ),
    text: "My Switch"
)
```

```swift
// Initialize a new switch view with images and attributed text.
let switch = SwitchUIView(
    isEnabled: true
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true,
    images: SwitchUIImages(
        on: UIImage(systemName: "on"), 
        off: UIImage(systemName: "off")
    ),
    attributedText: NSAttributedString(string: "My switch")
)
```

```swift
// Initialize a new switch view without images, text and attributedText.
let switch = SwitchUIView(
    isEnabled: true
    theme: theme,
    isOn: true,
    alignment: .left,
    intent: .main,
    isEnabled: true
)
```

There's a `SwitchUIViewDelegate` with optional function to receive tap events:
* `switchDidChange(_ SwitchUIView:, isOn: Bool)` - Event is called when user tap on switch and sends the new isOn state.

**Important note**: There is no action when the user tap on the text.

### SwiftUI

```swift
// Initialize a new switch view and update it with all modifiers.
let switch = SwitchView(
    isOn: true,
    theme: theme,
    intent: .main,
    alignment: .left
)
.images: SwitchImages(
    on: Image(systemName: "on"), 
    off: Image(systemName: "off")
)
.text: "My switch"
.attributedText: NSAttributedString(string: "My switch")
.disabled(false)
```

**Important note**: There is no action when the user tap on the text.

# Tabs
Tabs are the same as Segmented controls in UIKit. They have a list of horizontal items, each of which may be selected. Each tab element may have an icon, a title and a badge. Elements in the tab may be equally spaced to occupy the full width of the view. If the view is not wide enough to each tab, it will automatically become scrollable.

## Specifications
The tab specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/7461a4-tabs).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/tab_anatomy.png)

## Usage
The tab is available in both UIKit and SwiftUI

### TabUIView (UIKit)

A tab can be initialized with just titles
Parameters:
* `theme`: Theme, the current theme to be used with the component.
* `intent`: TabIntent, intent on which colors will be base. The default value is `.basic`
* `tabSize`: TabSize, the size of the tabs. The default value is  = `.md`.
* `titles`: [String], a list of titles.
* `apportionsSegmentWidthsByContent`: Bool, determines whether each tab size is to depend on it's content or the space available. The default value is `false`.

Or it can be initialized with just images
Parameters:
* `theme`: Theme, the current theme to be used with the component.
* `intent`: TabIntent, intent on which colors will be base. The default value is `.basic`
* `tabSize`: TabSize, the size of the tabs. The default value is  = `.md`.
* `icons`: [Image], a list of icons.
* `apportionsSegmentWidthsByContent`: Bool, determines whether each tab size is to depend on it's content or the space available. The default value is `false`.

Or it can be initialized with content which contains both image and title
Parameters:
* `theme`: Theme, the current theme to be used with the component.
* `intent`: TabIntent, intent on which colors will be base. The default value is `.basic`
* `tabSize`: TabSize, the size of the tabs. The default value is  = `.md`.
* `content`: [TabItemUIContent], a list of content.
* `apportionsSegmentWidthsByContent`: Bool, determines whether each tab size is to depend on it's content or the space available. The default value is `false`.

Retrieving Tab changes:

* `publisher: some Publisher<Int, Never>` - Tab selection changes are published to the publisher. The index of the new selected tab is published.
* `delegate: TabUIViewDelegate?` - It is possible to set a delegate, to be notified of tab changes.
* It is possible to set an action for `valueChanged` which will be triggered when a tab changes.

Tab control:

* `badgeForSegment(at index: Int) -> UIView?` - Return a badge of the specified tab.
* `actionForSegment(at index: Int) -> UIAction?` - Return the action of a specific tab or segment.
* `setAction(_ action: UIAction, forSegmentAt index: Int)` - Set an action for the tab at the given index. This will be call, when the tab is tapped.
* `numberOfSegments: Int` - The number of tabs
* `segment(at index: Int) -> TabItemUIView?` - Return the tab at the given index
* `addSegment(with icon: UIImage, animated: Bool = false)` - Add a new tab
* `addSegment(with title: String, animated: Bool = false)` - Add a new tab
* `addSegment(withImage icon: UIImage, andTitle title: String, animated: Bool = false)` - Add a new tab
* `insertSegment(with icon: UIImage, at index: Int, animated: Bool = false)` - Insert a new tab.
* `insertSegment(with title: String, at index: Int, animated: Bool = false)` - Insert a new tab.
* `insertSegment(withImage icon: UIImage, andTitle title: String, at index: Int, animated: Bool = false)` - Insert a new tab.
* `setSegments(withImages icons: [UIImage])` - Update all content.
* `setSegments(withTitles titles: [String])` - Update all content.
* `setSegments(withContent content: [TabUIItemContent])` - Update all content.
* `setEnabled(_ isEnabled: Bool, at index: Int, animated: Bool = false)` - Enable a tab.
* `isEnabledForSegment(at index: Int) -> Bool` - Returns whether the given segment is enabled or not.
* `removeAllSegments()` - Remove all segments.
* `removeSegment(at index: Int, animated: Bool)` - Remove the segment at the given index.
* `selectedSegmentIndex: Int` - Set/Get the current selected tab.
* `scrollToSelectedSegement(animated: Bool)` - Scroll to selected tab.

### TabView (SwiftUI)

Initialization with just titles
Parameters
* `theme: Theme` - The current theme
* `intent: TabIntent = .basic` - The intent, default is basic
* `tabSize: TabSize = .md` - The tab size, the default is medium.
* `titles: [String]` - The titles of the tabs.
* `selectedIndex: Binding<Int>` - The current selected tab

Initialization with just images
Parameters
* `theme: Theme`
* `intent: TabIntent = .basic`
* `tabSize: TabSize = .md`
* `icons: [Image]`
* `selectedIndex: Binding<Int>`

Initialization with images and titles
* `theme: Theme`
* `intent: TabIntent = .basic`
* `tabSize: TabSize = .md`
* `content: [TabItemContent]`
* `selectedIndex: Binding<Int>`

View Modifiers
* `apportionsSegmentWidthsByContent(_ value: Bool)` - indicate whether width of the tabs should calculated ba the content 
* `disabled(_ disabled: Bool, index: Int)` - enable/disable a specific tab
* `disabled(_ disabled: Bool)` - enable/disable all tabs
* `selected(index: Int)` - set the selected tab
* `content(_ content: [TabItemContent])` - change the content of the tab
* `badge(_ badge: BadgeView?, index: Int)` - set a badge on a tab


# Tag
Tags are used to label content and help users quickly recognize info about them: Categories, Status... Can be applied with different colors and designs that are associated with a content due to its characteristics: new content, unvisited content, featured content... Users can’t interact with Tags.

## Specifications
The tag specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/295e88-tag).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/tag_anatomy.png)

## Usage
Tag is available both in UIKit and SwiftUI. 

### TagUIView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `intent`: The intent of the tag, e.g. main, support
* `variant`: The tag variant, e.g. `outlined`, `filled`, `tinted`.
* `iconImage`: An icon used in tag.
* `text`: The text of the tag.
* `attributedText`: The attributed text of the tag.

**Note**: you can use Tag with text and/or icon. But one of these properties is a must have!

### TagView
Parameters:
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)

Default values:
* `intent`: `.main`.
* `variant`: `.filled`.
* `iconImage`: `nil`.
* `text`: `nil`.
* `attributedText`: `nil`.

Modifiers:
* `.intent(TagIntent) -> Self`.
* `.variant(TagVariant) -> Self`.
* `.text(String?) -> Self`.
* `.attributedText(_ attributedText: AttributedString?) -> Self`.
* `.iconImage(Image?) -> Self`.
* `.accessibility(String, String? = nil) -> some View`: first parameter is the accessibility identifier. Second -- is the label identifier. If value is nil and text is set, the label identifier will be the text value. Returns current Tag view.

**Note**: You must use the Modifier to add at least iconImage or/and text.

## Examples
### TagUIView

```swift
let iconImage = UIImage(named: "tag_image") ?? UIImage()

// Tag with both icon and text
let fullTagView = TagUIView(
    theme: self.theme,
    intent: .alert,
    variant: .tinted,
    iconImage: iconImage,
    text: "Tag with text"
)

// Tag with both icon and attributedText
let fullTagView = TagUIView(
    theme: self.theme,
    intent: .alert,
    variant: .tinted,
    iconImage: iconImage,
    attributedText: NSAttributedString(string: "Tag with text")
)

// Tag with icon only
let iconTagView = TagUIView(
    theme: self.theme,
    intent: .danger,
    variant: .filled,
    iconImage: iconImage
)

// Tag with text only
let textTagView = TagUIView(
    theme: self.theme,
    intent: .info,
    variant: .outlined,
    text: "Tag with text only"
)

// Tag with attributedText only
let textTagView = TagUIView(
    theme: self.theme,
    intent: .info,
    variant: .outlined,
    attributedText: NSAttributedString(string: "Tag with text only")
)
```

### TagView

```swift
// Tag with both icon and text
TagView(theme: self.theme)
    .intent(.neutral)
    .variant(.tinted)
    .iconImage(Image("checkbox"))
    .text("Tag with text only")
    .accessibility(identifier: "MyTag0",
                   label: "It's my first tag")

// Tag with both icon and attributedText
TagView(theme: self.theme)
    .intent(.neutral)
    .variant(.tinted)
    .iconImage(Image("checkbox"))
    .attributedText(AttributedString"Tag with text"))
    .accessibility(identifier: "MyTag0",
                   label: "It's my first tag")

// Tag with icon only
TagView(theme: self.theme)
    .intent(.support)
    .variant(.filled)
    .iconImage(Image("checkbox"))
    .accessibility(identifier: "MyTag1",
                   label: "It's my second tag")

// Tag with text only
TagView(theme: self.theme)
    .intent(.success)
    .variant(.outlined)
    .text("It's my third tag")
    .accessibility(identifier: "MyTag2",
                   label: nil)

// Tag with text only
TagView(theme: self.theme)
    .intent(.success)
    .variant(.outlined)
    .attributedText(AttributedString"Tag with text"))
    .accessibility(identifier: "MyTag2",
                   label: nil)
```

# TextField & TextFieldAddons
The TextField component allows users to write in the space provided for the content.  
It has optional embedded left and right views.  

The TextFieldAddons adds a left and right addons management on top of the TextField.  

At most you could have
`[Left Addon, [Left View, TextField, Right View], Right Addon]`

## Specifications
The TextField specifications on Zeroheight are [here](https://zeroheight.com/1186e1705/v/latest/p/773c60-input--text-field).

## UIKit

### `TextFieldUIView`

`TextFieldUIView` is a subclass of the native `UITextField` so you can use it as usual.  

To access left and right views, use
```swift
    var leftView: UIView? { get set }
    var rightView: UIView? { get set }
```
Do note that when setting left and/or right views, the TextField needs to be refreshed (as it is for UITextField)

### `TextFieldAddonsUIView`

`TextFieldAddonsUIView` is a `UIControl` that embbeds a `TextFieldUIView` inbetween a `leftAddon: UIView?` and a `rightAddon: UIView?`.

To access left and right addons, use
```swift
    var leftAddon: UIView? { get }
    var rightAddon: UIView? { get }

    func setLeftAddon(_ leftAddon: UIView?, withPadding: Bool) {}
    func setRightAddon(_ leftAddon: UIView?, withPadding: Bool) {}
```

## Properties
- `theme`: The textfield's current theme
- `intent`: The textfield's current intent

# Textlink
A textlink is a reference to a resource.

It can be external (e.g. a different web page) or internal (e.g. a specific element in the current page).

## Specifications
The textlink specifications on Zeroheight is [here](https://spark.adevinta.com/1186e1705/p/75ed11-textlink).

![Figma anatomy](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/textlink_anatomy.png)

## Usage
Textlink is available both in UIKit and SwiftUI.

### UIKIt

#### Properties
* `theme`: The current Spark-Theme. [You can always define your own theme.](https://github.com/adevinta/spark-ios/wiki/Theming#your-own-theming)
* `text`: The text of the text link.
* `intent`: The intent of the text link.
* `textHighlightRange`: The optional range to specify the highlighted part of the text link.
* `typography`: The typography of the text link.
* `variant`: The variant of the text link.
* `image`: The optional image of the text link.
* `alignment`: The alignment of the text link.
* `textAlignment`: The text  alignment  of the textlink. Default is **.natural**.
* `lineBreakMode`: The line break mode of the textlink. Default is **.byTruncatingTail**.
* `numberOfLines`: The number of lines of the textlink. Default is **1**.
* `isHighlighted`: A Boolean value indicating whether the text link draws a highlight.

#### Published Properties:
* `tapPublisher`: The publisher used to notify when the user tap on the textlink.

#### Initialization

There is only one possibility to initialize the textlink.

```swift
let textLink = TextLinkUIView(
    theme: theme,
    text: "My textLink",
    textHighlightRange: NSRange(location: 3, length: 8), // Optional. Default is nil.
    intent: .main,
    typography: .body1,
    variant: .underline,
    image: UIImage(named: "textlink_image"), // Optional.
    alignment: .trailingImage // Default is .leadingImage.
)
```

#### Constraints

You can change the **label compression resistance priority** and the **label hugging priority** with this two methods:

```swift
myTextLink.setLabelContentCompressionResistancePriority(.defaultHigh, for: .horizontal)
myTextLink.setLabelContentHuggingPriority(.defaultHigh, for: .horizontal)
```
### SwiftUI

#### Initialization

There is only one possibility to initialize the textlink.

```swift
let textLink = TextLinkView(
    theme: theme,
    text: "My textLink",
    textHighlightRange: NSRange(location: 3, length: 8), // Optional. Default is nil.
    intent: .main,
    typography: .body1,
    variant: .underline,
    image: Image(named: "textlink_image"), // Optional.
    alignment: .trailingImage, // Default is .leadingImage.
    action: {
        print("My textLink is tapped !")
    }
)
```

# Text-View

# TopBar
