Sections: [Stylus](#stylus) | [Freestyler](#freestyler) | [automatic](#automatic-installation-from-userstylesorg) | [manual ](#manual-installation) installation - [Firefox](#firefox) or [Webkit browsers](#chrome-and-modern-opera))

# Stylus

This addon is a fork of Stylish before it became part of SimilarWeb in Jan 2017 (see [issue #455](https://github.com/StylishThemes/GitHub-Dark/issues/455)).
> Support for stylish was removed due to data collection, (see [issue #683](https://github.com/StylishThemes/GitHub-Dark/issues/683)).

At this time it is only available for Chrome:

* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/)
* [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)
* [Opera](https://addons.opera.com/en-gb/extensions/details/stylus/)

Since it is a fork, it interacts with userstyles.org in same manner as before.

# Freestyler

For this method of applying the Gitter Inspired Dark style, you will first need the Freestyler browser extension/addon. It is available for:

* [Firefox](https://freestyler.ws/download.php?browser=firefox)
* [Opera](https://addons.opera.com/en/extensions/details/freestyler/)
* [Safari](https://freestyler.ws/download.php?browser=safari)

The style can usually be installed automatically from userstyles.org, with Safari possibly being an exception, where you install the Style by using the <kbd>S</kbd> button and searching for `Gitter Inspired Dark`. Manual installation is also possible, as described below.

# Automatic installation from userstyles.org

Go to https://userstyles.org/styles/160316/ to find the Gitter Inspired Dark style.

<!-- Below the description, click on the "Advanced Style Settings" then make your desired selections (described from left-to-right, and top-to-bottom):

### Base color scheme

Use the color picker to choose a "base color". Essentially all the links and highlighted panels on GitHub will use this selected color.

### GitHub syntax theme

Select one of the supported GitHub syntax themes. This syntax highlighting theme is used in GitHub's markdown.

### CodeMirror syntax theme

Select one of the supported CodeMirror syntax themes. This syntax highlighting theme is used when editing Gist's and wiki pages.

### Jupyter syntax theme

Select one of the supported Jupyter syntax themes. This syntax highlighting theme is used in Jupyter Notebook pages.

This is the only theme where you can [preview the style in this demo](http://stylishthemes.github.io/GitHub-Dark/).

### Background image

* The "default" background (base64 encoded image) has light diagonal blocks.
* The "original" background (base64 encoded image) has vertically and horizontally oriented blocks in various grey scale.
* You can provide a link to your own background image. Please see the [[Image]] wiki page for more details on how to do this to get around GitHub's Content Security Policy.
* Or, upload an image (this converts the image into a base64 encoded code).

### Background image type

Choose how to apply the background image:

* Tiled - Tiles the background image both horizontally and vertically (using `background-repeat: repeat`).
* Fit - Set the background to fit the window (using `background: cover`).

### Background image attachment

Choose how to attach the background image:

* Fix - The background remains fixed while scrolling the page both horizontally &amp; vertically.
* Scrolled - The background scrolls while the page scrolls.

### Code tab size

Choose an available code tab size:

* Choices are 2, 3, 4, 5 and 8 - if you don't see your choice, open an issue to let us know.
* This sets the tab size only within code blocks and only when tabs are used in the code.

### Code font

Choose a code font family

* This font *must* be installed in your OS to be visible.
* The script does not use `@font-face` to load in external fonts due to GitHub's Content Security Policy (CSP).
* The chosen name is added first to a font stack and applied to all code blocks.

### Code wrap

Choose how code is to be wrapped

* Wrap - globally set long code blocks to automatically wrap at the edge of the viewport.
* No Wrap - keep the default behavior where you must scroll horizontally to view the overflowing code.

-->
### Install or Update

Click the <kbd>Install Style</kbd> (Stylus) button if installing for the first time.

The button will change to <kbd>Style Installed</kbd> subsequent visits will display <kbd>Update Style</kbd> if the userstyle is already installed.
<!--
Since userstyles.org was updated with a new layout, it appears to not remember these custom settings, so you will likely need to re-apply each customization manually.
-->
# Manual installation

Manual installation varies between browsers as described below.

### Firefox

#### In the browser, open the User Styles option page:
 * Either click on the Stylish icon.
 * Or, open the Firefox menu, click on Add-ons, then choose the "User Styles" tab.
 * The <kbd>Install From URLs...</kbd> button can be used:
   > It installs the style from userstyles.org website (using default settings).
 * Enter `https://userstyles.org/styles/160316/gitter-inspired-dark`.
 * Or, use the <kbd>Write New Style</kbd> button to open a new window:
 * Name the Style, `Gitter Inspired Dark` or whatever you desire.
 * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd> then <kbd>Ctrl</kbd>+<kbd>C</kbd>) the default, then paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space below the Style Name.
 * Check for Errors, Preview or Save.
 * Finally, open any Userstyles page and enjoy! Your corneas love you.

### Chrome and modern Opera

#### Further style editing:
 * Because webkit does not use `@-moz-document`, if not already done in the editing step, you will need to remove all 3 instances from the CSS

      ```css
      @-moz-document domain("userstyles.org") {
      ```
 * This will leave the comment at the top `/*! Name    : Travis CI Inspired Dark Extended...` of the style.
 * Now remove the closing bracket `}` from the end of the file.
#### In the browser, open the User Styles option page.
 * Click on the Stylus icon, then choose <kbd>Manage installed styles</kbd>.
 * Or, open the browser options, find the Extensions page ("More Tools" &gt; "Extensions" in Chrome) and choose Stylish options.
 * Click on the <kbd>Write new style</kbd> button:
 * Name the Style, <kbd>Travis CI Inspired Dark Extended</kbd> or whatever you desire.
 * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd> then <kbd>Ctrl</kbd>+<kbd>C</kbd>) the defaul, tthen paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space next to the Style Name.
 * Now you'll need to update the `Applies to` section:
    * Select `URLs on the domain`, then enter the following into the input next to it.

       ```js
       userstyles.org
       ```
 * Finally, open any Userstyles page and enjoy! Your retinas love you.