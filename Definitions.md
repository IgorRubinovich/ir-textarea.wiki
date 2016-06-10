This is a list of terms used in documentation and issues. It *does not* currently correspond to HTML5 standard, but it would be lovely to fix this in the future, since the definitions easily map to the standard.

### Block
refers to a paragraph-level block (utils.isNonCustomContainer)

### Bare node
Bare node refers to a node sitting immediately under the editor 

### Caption 
any text node that sits in a custom element's light dom and its parent has a "contenteditable" attribute (this is open to discussion but that's how the caretNavigator would navigate into it)

### Atomic block 
refers to `<br>`, `<img>` and other elements that can't have children (see utils.canHaveChildren)
