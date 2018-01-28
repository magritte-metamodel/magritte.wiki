## Collection model - Add new object. This type of thing is frequently needed behind a button

```smalltalk
add
	self new asMagritteMorph
		addButtons;
		addWindow;
		onAnswer: [ :newProject | self projects add: newProject ];
		openInWorld
```

## On-the-Fly Description Modification
Subclass MAAdaptiveModel. The original Magritte paper mentioned (on page 10) turning it into a Trait so it could be applied to *any* class