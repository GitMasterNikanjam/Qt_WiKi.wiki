# Qt Style Sheets for `QPushButton`

This guide explains how to style `QPushButton` controls with Qt Style Sheets (QSS), including colors, borders, spacing, fonts, icons, selectors, and interaction states. The examples target Qt Widgets and can be pasted into the `styleSheet` property in Qt Designer or adapted for C++.

> QSS looks similar to CSS, but it is a smaller Qt-specific style system. A CSS property is not automatically supported by QSS, and some widget properties are better set in Qt Designer or C++.

## 1. Applying a style sheet

### In Qt Designer

1. Select the button.
2. Find `styleSheet` in the Property Editor.
3. Click the `...` button and enter the QSS rules.
4. Preview the form and adjust the button's `minimumSize`, `maximumSize`, and layout separately when needed.

You can apply a style sheet to one button, a parent widget, or the whole application. A style on a parent can affect matching child buttons. For predictable results, give important controls an `objectName` and target them explicitly.

### In C++

```cpp
ui->overviewButton->setStyleSheet(
    "QPushButton { color: white; background-color: #0866F5; }"
);
```

For a project-wide theme, set the style sheet on the `QApplication` or a top-level widget. A widget-level style sheet generally takes precedence over inherited styling.

## 2. QSS rule structure and selectors

A rule has a selector and a declaration block. Declarations are separated by semicolons; each declaration ends with a semicolon by convention.

```css
QPushButton {
    color: white;
    background-color: #0866F5;
}
```

Common selectors:

```css
/* Every QPushButton matched by this style sheet */
QPushButton { }

/* A button with this objectName */
QPushButton#overviewButton { }

/* A checked button */
QPushButton:checked { }

/* A disabled button */
QPushButton:disabled { }

/* A button that is a direct child of sidePanel */
QFrame#sidePanel > QPushButton { }
```

You can combine a widget selector with a state, for example `QPushButton#overviewButton:hover`. Use the `objectName` from the Property Editor, not the button's visible text.

## 3. Common properties

| Purpose | QSS properties | Notes |
|---|---|---|
| Text and fill colors | `color`, `background-color` | Use named colors or hex values such as `#F2F6FC`. |
| Border | `border`, `border-width`, `border-style`, `border-color` | Example: `border: 1px solid #31506B;`. |
| Rounded corners | `border-radius` | Set to `0px` for square corners. |
| Inner spacing | `padding`, `padding-left`, `padding-right`, `padding-top`, `padding-bottom` | Adds space between the content and the button edge. |
| Font | `font`, `font-family`, `font-size`, `font-weight`, `font-style` | Example: `font-size: 11pt; font-weight: bold;`. |
| Text alignment | `text-align` | Common values include `left`, `right`, and `center`. |
| Minimum/maximum dimensions | `min-width`, `max-width`, `min-height`, `max-height` | Useful, but layouts and size policies also affect final geometry. |
| Background image | `background-image`, `background-repeat`, `background-position` | For decorative backgrounds; use a button icon for a normal icon beside text. |
| Mouse cursor | `cursor` | Support can vary by Qt version/style; set the widget's `cursor` property in Designer when consistency matters. |

The `margin` property is not a reliable way to position a `QPushButton` in a layout. Use layout spacing, contents margins, and size policies for geometry.

## 4. Button interaction states

QSS can give a button a different appearance for different states:

| Selector | When it applies |
|---|---|
| `:hover` | The pointer is over the button. |
| `:pressed` | The button is being pressed. |
| `:checked` | A checkable button is checked. Set the Designer `checkable` property to `true`. |
| `:disabled` | The button is disabled. |
| `:enabled` | The button is enabled. |
| `:focus` | The button has keyboard focus. |
| `:default` | The button is the dialog's default button. |
| `:flat` | The button's `flat` property is true. |
| `:open` | A button with a menu has its menu open. |

Example with distinct states:

```css
QPushButton {
    color: #F2F6FC;
    background-color: #10263B;
    border: 1px solid #49647E;
    border-radius: 6px;
    padding: 8px 14px;
}

QPushButton:hover {
    background-color: #193A58;
    border-color: #78B7F2;
}

QPushButton:pressed {
    background-color: #082D68;
}

QPushButton:disabled {
    color: #78899A;
    background-color: #111C27;
    border-color: #283744;
}

QPushButton:focus {
    border: 2px solid #75B7FF;
}
```

## 5. Example: a dark HMI navigation button

Set the button's `objectName` to `overviewButton`, its `checkable` property to `true`, and its icon and `iconSize` properties in Designer. Then use:

```css
QPushButton#overviewButton {
    color: #F2F6FC;
    background-color: transparent;
    border: 1px solid transparent;
    border-radius: 6px;
    padding: 8px 12px;
    text-align: left;
    font-family: "Segoe UI";
    font-size: 11pt;
    font-weight: 600;
}

QPushButton#overviewButton:hover {
    background-color: #142B42;
    border-color: #29455F;
}

QPushButton#overviewButton:pressed {
    background-color: #064DBA;
}

QPushButton#overviewButton:checked {
    color: white;
    background-color: #0866F5;
    border-color: #0866F5;
    font-weight: bold;
}

QPushButton#overviewButton:disabled {
    color: #718096;
    background-color: transparent;
}
```

For a group of navigation buttons, use a `QButtonGroup` with `exclusive` enabled so only one button stays checked. Set each button's `checkable` property to `true`.

## 6. Example: a red STOP button

```css
QPushButton#stopButton {
    color: white;
    background-color: #D91526;
    border: 1px solid #FF4654;
    border-radius: 8px;
    padding: 12px 22px;
    font-size: 15pt;
    font-weight: bold;
}

QPushButton#stopButton:hover {
    background-color: #F02032;
}

QPushButton#stopButton:pressed {
    background-color: #A80D1A;
}

QPushButton#stopButton:disabled {
    color: #C7A5A8;
    background-color: #51252A;
    border-color: #704147;
}
```

QSS changes appearance only. Connect the button to the actual stop action in C++ and decide carefully when it should be enabled.

## 7. Example: a green connection button

```css
QPushButton#connectButton {
    color: white;
    background-color: #08A832;
    border: 1px solid #39E45F;
    border-radius: 7px;
    padding: 8px 16px;
    font-weight: bold;
}

QPushButton#connectButton:hover {
    background-color: #0BC642;
}

QPushButton#connectButton:pressed {
    background-color: #087A2A;
}
```

If the button text changes to `Disconnect` after connection, update the text and state in code. A dynamic property can also select a style, as shown below.

## 8. Example: styling by a dynamic property

You can set a dynamic property on a widget in C++ and match its value in QSS:

```cpp
ui->connectionButton->setProperty("connectionState", "connected");
ui->connectionButton->style()->unpolish(ui->connectionButton);
ui->connectionButton->style()->polish(ui->connectionButton);
ui->connectionButton->update();
```

```css
QPushButton[connectionState="connected"] {
    background-color: #08A832;
    color: white;
}

QPushButton[connectionState="disconnected"] {
    background-color: #31475A;
    color: #EAF1F8;
}
```

The `unpolish`/`polish` calls refresh the style after changing a dynamic property.

## 9. Icons and text

For an icon beside a button label, prefer the widget properties rather than using a background image:

- Set `icon` to an image or Qt Resource path, such as `:/icons/home.svg`.
- Set `iconSize`, for example `24 x 24`.
- Set `text` to the button label.
- Use padding and text alignment in QSS for the visual spacing.

QSS does not provide a general-purpose flex or grid layout for positioning a normal `QPushButton` icon and label. If the icon/text arrangement needs more control, use a `QToolButton` with `toolButtonStyle`, or place a `QLabel` and a text-only button inside a small layout.

For menu indicators, `QPushButton::menu-indicator` is a subcontrol that can be styled when the button has a menu:

```css
QPushButton::menu-indicator {
    image: url(:/icons/arrow-down.svg);
    subcontrol-position: right center;
    subcontrol-origin: padding;
    width: 12px;
    height: 12px;
}
```

## 10. Styling a whole button group

Apply a common style to all buttons inside a named frame, and then override special buttons by object name:

```css
QFrame#sidePanel QPushButton {
    color: #F2F6FC;
    background-color: transparent;
    border: none;
    border-radius: 5px;
    padding: 8px 10px;
    text-align: left;
}

QFrame#sidePanel QPushButton:hover {
    background-color: #142B42;
}

QFrame#sidePanel QPushButton:checked {
    background-color: #0866F5;
    color: white;
}

QFrame#sidePanel QPushButton#stopButton {
    background-color: #D91526;
}
```

In Designer, set the parent frame's `objectName` to `sidePanel`. More specific selectors, such as `QPushButton#stopButton`, are useful for exceptions.

## 11. What a button style sheet does not replace

Use Qt Designer properties and layouts for widget behavior and geometry:

- `minimumSize`, `maximumSize`, `sizePolicy`: size constraints and how the button grows.
- `checkable`, `checked`, `autoDefault`, `default`, `flat`: built-in button behavior.
- `icon`, `iconSize`, `text`: button content.
- Layout margins, spacing, and stretch: position and distribution of controls.
- Signals and slots: what happens when a button is clicked.

QSS should mainly control visual appearance. A button's final size is affected by its layout, size policy, text, icon, font, and minimum/maximum dimensions.

## 12. Common problems

### The background color does not appear

Set a background and border explicitly. Native platform styles may otherwise draw the button in a way that hides the fill. For example:

```css
QPushButton {
    background-color: #10263B;
    border: 1px solid #49647E;
}
```

### The checked style never appears

Set `checkable` to `true`. A button that is not checkable cannot remain checked. For a menu, use an exclusive `QButtonGroup` if only one selection should be active.

### Every button changed when only one should change

Use an object-name selector, such as `QPushButton#overviewButton`, or scope the rule to a parent, such as `QFrame#sidePanel QPushButton`.

### The icon and label are not positioned as expected

Set `icon` and `iconSize` on the button itself. Use `QToolButton` or a small layout with separate widgets when you need precise positioning.

### The button does not resize with the window

Use a layout and an appropriate `sizePolicy`; QSS is not a layout manager. Set `Expanding` where the button should take available space and use layout stretch factors to control proportions.

## 13. Quick reference

```css
QPushButton#objectName { /* normal */ }
QPushButton#objectName:hover { /* pointer over button */ }
QPushButton#objectName:pressed { /* being pressed */ }
QPushButton#objectName:checked { /* checked, if checkable */ }
QPushButton#objectName:disabled { /* unavailable */ }
QPushButton#objectName:focus { /* keyboard focus */ }
```

For the HMI navigation, a useful starting palette is:

| Use | Color |
|---|---|
| Main background | `#061526` |
| Navigation hover | `#142B42` |
| Selected navigation item | `#0866F5` |
| Normal text | `#F2F6FC` |
| Subtle border | `#29455F` |

