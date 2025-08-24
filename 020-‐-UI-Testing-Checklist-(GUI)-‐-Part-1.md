## UI Testing Checklist (GUI) 

* [GUI MindMap IMG](https://drive.google.com/file/d/1X6EPJW-Ojl3Xpv99qrnOV4wU8FuekmtO/view)
* [GUI MindMap](https://drive.google.com/file/d/1Af9nuxa12Aj9hSo3jzrLrO4usCAnE_zq/view)

## General – UI Testing Checklist (GUI)

1. **Proper field level error message should be displayed on validation failure**
2. **Tab order should go in a sequence on the page**
3. **Attractive UI**
4. **UI of the page should not look clumsy**
5. **Responsive**
    - Application should display and work correctly at reduced/different sizes
6. **Mouse \& Keyboard**
    - Can use with Mouse
    - Can use with Keyboard
    - Mouse cursor should change according to the UI element
        - Hand symbol for Radio buttons
        - Arrow for Checkbox fields
        - Hand symbol for Hyperlinks
        - Blinking Cursor symbol for enabled text fields
        - Hand symbol for Buttons and Options
        - Arrow symbol for disabled fields
7. **Color Consistency**
    - All the pages and UI elements on the pages should have proper color consistency
8. **Size of the UI element**
    - Minimum allowed length
    - Minimum allowed length - 1
    - Maximum allowed length
    - Maximum allowed length + 1
9. **Common Checks for UI elements**
    - Position of the UI element
    - Width of the UI element
    - Height of the UI element
    - Alignment of UI element
    - Disabled / Enabled UI element
    - Tool Tip Display
    - Have proper and aligned Labels
    - UI elements are not overlapping
    - UI elements are not going out of the Screen
    - UI elements should have proper color consistency across the application
    - What should this UI element accept
        - Characters
        - Numbers
        - Special Characters
10. **Zoom in and Zoom out**
11. **Full Screen mode**
***

## Text – GUI Testing Checklist

- Check for Spelling mistakes
- Check for Grammatical mistakes
- Check whether the text is readable
- Check for Font Size, Color, and Family
- Check the alignment of text (Should be left aligned)
- Check Text is not overlapping with any element
- Check Text is not going outside the page
- Page Headings and Page Text are distinguished properly

***

## Text Fields – GUI Testing Checklist

- Text Box or Text Area
- Correct Labels are displayed for text fields
- Label texts are aligned properly with text fields
- Readonly Text field should not accept any text
- Check for any prepopulated values


### Disabled

- Disabled Text fields should be greyed out
- Disabled text fields should not accept any text
- Disabled text fields should not be editable


### Enabled

- Enabled Text fields should accept text
- Place holders
- Prepopulated values
- Insert Cursor for enabled text fields
- Red * symbol for Mandatory fields
- Mandatory fields should not accept blank values
- Size of the characters it should accept
- Width and height of the text field
- Acceptance of Characters, Numbers and Symbols
- Check for Formatted Text Box
- Browse Button Text Fields
- Scroll bar for Text Fields
- Selecting text inside text fields using Shift + Arrow Key


#### Check with:

- Special Characters: `“ ‘ ` | / \ , ; : \& < > ^ * ?`
- Accented Characters: `ââââçéééëïñôôôö`
- Blank
- Single Space
- Multiple Spaces
- Leading Spaces
- Invalid email address

***

## Dropdown – GUI Testing Checklist

- Arrow Sign shown on the dropdown
- Selecting the Arrow sign should display the list
- Default selected option in the dropdown
- Mandatory field should force to select a value
- Enter first letter of the option should select the option
- Should not be empty
- Scroll bar if more options in the dropdown and few options are shown
- Alignment of options in the Dropdown
- Correct Label for the Dropdown field
- Alignment of Label with the Dropdown field
- After clicking or selecting an option, dropdown should be highlighted
- Sorting order as per requirements

***

## Buttons – GUI Testing Checklist

- Checking Enabled or Disabled
- Checking Clickable and working
- Tab key and Enter key can select this Button
- Check Button alignment with other things on the page
- Correct label is displayed on the Button
- Checking with Single and Double Click
- Hovering the mouse should highlight the button
- Spacebar key can click this button
- Buttons across the website have similar font, color and shape
- Enter or Spacebar keys should select 'OK' button in the Alerts etc.
- ESC keys should select 'Cancel' buttons in the Alerts etc.

***

## CheckBox – GUI Testing Checklist

- Check whether Checkbox is in Enabled or Disabled state
- Check whether the Checkbox is checked or unchecked by default
- Check whether the Checkbox has correct label text
- Check Tab key is able to highlight the checkbox
- Check whether we can check or uncheck it using mouse
- Check whether we can check or uncheck using Spacebar key
- Check disabled checkbox is not editable
- Check checkbox is aligned properly on the page

***

## Radio Button – GUI Testing Checklist

- Check whether the default radio button is selected
- Check only one radio option from the group should be selected
- Check proper label is provided for the radio button
- Check selecting the radio option using mouse click
- Checking Tab keyboard key can highlight the radio button and navigate to other radio options and select using arrow keys
- Checking disabled radio button should not be editable
- Check radio button is properly aligned

***

## Hyperlinks – GUI Testing Checklist

- Standard color to identify the Hyperlinks
- Clicking the hyperlink using mouse
- Hyperlink should take us to correct place
- Tab and Enter keys for clicking Hyperlink
- Ctrl + Clicking the Hyperlink should open in new tab
- No Broken Hyperlinks
- Color on hovering the Hyperlink
- Properly aligned
- Same color and style across the website
- Hyperlink should have the correct text

***

## Images – GUI Testing Checklist

- Images are getting displayed
- Good resolution images are used (i.e. Images having clarity without blur)
- Alignment of Images
- Size of the Images

***

## Logo – GUI Testing Checklist

- Visible
- Clear
- Clickable
    - Should take the user to the Home page

***

## Menus its Options – GUI Testing Checklist

- Hovering Menus should change color
- Hovering Menu option should change its color

***

## Maps – GUI Testing Checklist

- Zoom in and Zoom out
- Working of Maps

***

## Messages – GUI Testing Checklist

- Are correct Error/Warning/Success messages displayed?
- Color of the messages


***

## Scroll bars – GUI Testing Checklist

- Size of the pages
- Size of the text fields
- Horizontal and Vertical Scroll bars

***

## Numerical Input Fields – GUI Testing Checklist

- Example: https://www.w3schools.com/tags/att_input_type_number.asp
- Verify invalid values like alphabets or symbols etc. are not accepted
- Verify valid values are intaken without any problem
- Verify space or blank is not accepted in first position or last position or any position
- Verify + and - options
- Verify the lowest and highest values per requirements
- Verify max+1 and min-1 values should not be accepted
- Verify with negative numbers
- Verify with zero
- Verify with Decimal
- Verify by adding numbers with , (e.g., 5,235,123)

***

### 16. Other (Special Cases)

| Checkpoint | Details |
| :-- | :-- |
| Various Scenarios | Anything not covered above (custom widgets, extensions etc.) |
| Environment Compatibility | All features work in supported browsers/devices |


***
