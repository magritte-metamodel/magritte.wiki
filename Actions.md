Actions are "DoIt"-able descriptions. They can e.g. show up as buttons in Magritte forms.

The action itself can be any valuable (e.g. aBlock, aSelector)

## Usage
```smalltalk
descriptionClipBaseline
	<magritteActionDescription>
	MAActionDescription new
		label: 'Copy Baseline Load Snippet'; "[1]"
		action: [ Clipboard clipboardText: self baselineLoadSnippet ];
		yourself
```
1. If `#action:` is `aSelector`, you can usually omit the `#label` and one will be generated therefrom. For other valuables, e.g. the block above, you will probably want to supply a label, since the source of the block does not make a great button label!