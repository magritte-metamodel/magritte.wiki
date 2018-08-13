## Generating Boilerplate from descriptions
For each instance-side description using a selector accessor, generate instance variables and accessors as needed.

### Example Usage
Let's say you have:
```smalltalk
MyObject>>#fieldDescription
	^ MAStringDescription new
		accessor: #field;
		yourself
```

Evaluating `MyObject instVarBoilerplateFromDescriptions` will generate on the instance-side: 1) a `field` instance variable, `#field` getter, and `#field:` setter, as needed.