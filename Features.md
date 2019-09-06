## Comparison via Descriptions

The message `#isSameAs:` determines whether the fields described by an object's Magritte descriptions are all equal for two objects. To have `#=` work the same way, simply delegate like so:
```smalltalk
= rhs
	^ self isSameAs: rhs
```
Note that, whenever you redefine `#=` it is important to redefine `#hash` appropriately. Luckily, there is `#maHash` which bitXor-s the field values. Another quick delegation and you're in business:
```smalltalk
hash
	^ self maHash
```