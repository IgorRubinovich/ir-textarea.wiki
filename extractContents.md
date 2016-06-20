This algorithm mimics [range.extractContents](https://developer.mozilla.org/en-US/docs/Web/API/Range/extractContents), 
returning a copy of content and structure between two DOM positions, optionally deleting the content between them from the original.

The reimplementation polyfills native [range](https://developer.mozilla.org/en-US/docs/Web/API/Range)'s lack of awareness of custom elements and Shadow DOM, especially when emulated/polyfilled by [Polymer](http://polymer-project.org)/[webcomponents.js](https://github.com/WebComponents/webcomponentsjs): using native extractContents will copy the Shadow DOM, crushing the custom element's structure and functionality and effectively turning them into garbage.

Since extractContents is used both internally by [execCommand](https://developer.mozilla.org/en/docs/Web/API/Document/execCommand) (think about cut/copy or the steps needed to wrap a segment of a text node in `<b>`) and externally by developer using contenteditable (e.g. [[splitNode]], [[paste]]), many of the native range methods become unusable on DOM that contains custom elements and/or itself sits under a custom element - both of which apply to ir-textarea.

For a given document and startPos, endPos:
<img src="https://photos-1.dropbox.com/t/2/AADzrTnzvFjgBLR1NET42CfbGvWQB-UApTdFzvw-qNaXrA/12/78221141/png/32x32/1/_/1/2/extract-document.png/ELGA2TwYmgEgAigC/thzcdVnXp47BBhYqdtNW_5r9_ruWURNUutA-gu5ysbs?size=1280x960&size_mode=3">

The algorithm will run in a BFS manner from top to bottom cloning all elements in the selection, accounting for "hanging" (incomplete block-level) selections at start and end of the provided range.
If passed the delete flag will collect appropriate nodes removing them from the original at the end of execution.

<img src="https://photos-4.dropbox.com/t/2/AAB721k5evy6oHNWjrTcHmi3gnICvEu1ja3mldlAfMnUfQ/12/78221141/png/32x32/1/_/1/2/extract-tree.png/ELGA2TwYmwEgAigC/e9biNopepCSrVdUqC4JycilqgXcAC4hn4NEz64w6AjI?size=1280x960&size_mode=3">