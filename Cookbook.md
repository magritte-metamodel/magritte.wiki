## Collection model - Add new object. This type of thing is frequently needed behind a button

```smalltalk
add
	self new asMagritteMorph
		addButtons;
		addWindow;
		onAnswer: [ :newProject | self projects add: newProject ];
		openInWorld
```

## Reading Fields Polymorphically
`anObject readUsing: aDescription` is implemented on both Object and Memento classes, so it will work in tricky situations where you may have either (e.g. container validation)

## On-the-Fly Description Modification
Subclass MAAdaptiveModel. The original Magritte paper mentioned (on page 10) turning it into a Trait so it could be applied to *any* class

## Extending Descriptions from the Outside
Let's say you have a description that you'd like to extend, but it's in a package that you can't modify. Just use the `magritteDescription:` annotation. For example:
```smalltalk
MARelationDescription>>#descriptionClassesWithMorphic: description
	<magritteDescription: #descriptionClasses>
	^ description
			morphClass: MATokenCompletionMorph;
			yourself
```

## Dynamic Options
INSERT DESCRIPTION HERE

## [FEATURE]: Print-By-Descriptions
  
Object>>#printMagritteOn: concatenates child descriptions into a print string and can easily be used like:
```smalltalk
MyDescribedObject>>#printOn: aStream
        self printMagritteOn: aStream
```