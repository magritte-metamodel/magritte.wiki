## Collection model - Add new object. This type of thing is frequently needed behind a button

```smalltalk
add
	self new asMagritteMorph
		addButtons;
		addWindow;
		onAnswer: [ :newProject | self projects add: newProject ];
		openInWorld
```