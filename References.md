What are they? There is very little documentation on this feature.

Here's some info pieced together from the ML:

In [probably the clearest answer](http://forum.world.st/MASingleOptionDescription-with-add-button-tp117102p117103.html), Lukas says:
>> 2) reference: MANazionalityModel description 
>> What's the sense of this declaration? 
>To render the label of the referenced object. 

> We use reference: to replace the normal full Magritte Description by 
a specialized one. When navigating from an order to an orderLine, 
we might not want to use the orderDescription of the orderLine. - [Stephan Eggermont](http://forum.world.st/reference-what-is-it-tp4805794p4813841.html)

From [a 2006 thread](http://forum.world.st/MA-labaled-options-tp116188.html`), it seems like a reference is a Magritte description that describing the options.

[Here](http://forum.world.st/MAToOneRelationDescription-dispaly-data-tp117214p117218.html), Lukas says:
> you want a different string to be displayed? If so, try this 
```
reference: (MAContainer with: (MAStringDescription new   
selectorAccessor: #printString; yourself)) 
```
>and implement your own printOn: method in your referenced object as   
you wish. 