Read through <a href="https://make.wordpress.org/accessibility/handbook/quick-start-guide/">The WordPress Accessibility Handbook</a>

## Heading structure

The H1 is the main heading representing the page title on every core page. For subsections, use a reasonable HTML heading structure — including the use of heading elements for page subsections. Heading markup should not be used for presentational purposes.

* Put your document title in an h1 tag.
* Nest your page sections and subsections in a sequential hierarchy of h2–h6.
* Don’t skip levels: For instance, always follow an h2 with either a h3 (child subsection heading) or a h2 (sibling section) but never an out-of-sequence h4.
* Never use headings for visual effects only, e.g., to bold text or increase font size.
* Don’t add extra functionality inside a heading, like links or buttons.

## Color Contrast

The WordPress project aims to maintain color contrast accessibility at <a href="http://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html" target="_blank">the WCAG AA level</a>. Minimum contrast requirements are 4.5:1 for font sizes rendering smaller than 24px or smaller and 3.0:1 for font sizes larger than 24px or 19px and bold.

* The contrast between the background and foreground colors for text should be a minimum ratio of 4.5:1 (see <a href="https://make.wordpress.org/accessibility/handbook/testing-and-development-tools/other-plugins-to-improve-accessibility/#color">Useful Tools: Color</a>).
* The contrast ratio applies to differently colored adjacent text, like link-text.
* The contrast ratio applies to all states of text, including `:focus` and `:hover`, and `:visited` for links.
* For font-sizes 24px or larger, or 19px when bold, the color contrast ratio must be a minimum of 3:1.
* Test your design palette in a <a href="https://developer.wordpress.org/themes/functionality/accessibility/#contrast-color-testing">color blindness simulator</a>.
* Avoid using color alone to distinguish important elements.

## Keyboard Accessibility

Users must be able to reach and successfully interact with all elements on the page that are actionable, including all form inputs, buttons and links by using the keyboard. They must be able to see a visual indicator of keyboard focus. You should be aware that keyboard events may operate differently when a screen reader is running.

If you can complete an action with a mouse, you must also be able to complete that action using the keyboard.