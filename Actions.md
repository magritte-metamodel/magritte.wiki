Actions, besides selectors, can now be any valuable (e.g. aBlock)

## Usage
```smalltalk
MAActionDescription new
		label: 'Copy Baseline Load Snippet'; "[1]"
		action: [ Clipboard clipboardText: self baselineLoadSnippet ];
		yourself
```
1. You will probably want to supply a label, since we don't have a selector. Magritte will still try to autocreate one, but from the source of the block.