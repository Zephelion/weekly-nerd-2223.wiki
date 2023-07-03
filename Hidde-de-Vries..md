# Weekly Nerd 19th of April

## Overview
This weeks weekly nerd I was accompanied by Hidde de vries an accesibility expert in front end development.

### Modals
Modals, also known as dialog boxes or pop-ups, are a common UI component used in web applications to display additional information, gather user input, or confirm actions. While modals provide a convenient way to interact with users, they also have certain limitations that developers should consider

### Light and explicit Dismiss
A light and explicit dismiss modal refers to a type of modal dialog that is designed to be unobtrusive and easy to dismiss for users. It aims to provide a clear and straightforward way for users to close or dismiss the modal when they no longer need it.

### Z-index
While using the CSS z-index property can be helpful for controlling the stacking order of elements on a webpage, it can also introduce certain problems if not used carefully.

### Takeways
* Dialog element is a semantic tag
* <div popover></div> is a new type of attribute
* Use popover for elements that are above the webpage
* Popover is not a semantic tag

### Popover
* Datepickers
* Toolpickers
* Widget
* Popover is placed above all content ignores z-index
* Popover will be closed when you press escape
* Popover is not supported anywhere only on chromium

### Disclosure widgets
HTML Details and Summary Elements: The HTML `<details>` and `<summary>` elements provide built-in support for creating disclosure widgets. The `<details>` element acts as a container for the content that can be expanded or collapsed, while the `<summary>` element serves as the visible toggle or label for the disclosure. When the user interacts with the summary element, the associated content within the details element is revealed or hidden.