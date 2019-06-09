Welcome to the Reflector wiki!

Reflector is a powerful wrapper for most forms of Java reflection, that is ideal for things like serialisation and UI generation from objects (seen in [JUI](https://github.com/knightzmc/jui). However, it can be used in any situation that would require reflection.
Before we begin, let's establish exactly what Reflector can and can't do

### Can Do:
* Obtain a structure of a class (similar to JavaScript prototype) that wraps constructors and properties (fields with getters and/or setters)
* Search all properties in a structure by name, type, annotation, or more
* Create new instances of a class without fully knowing parameters (dangerous, functionality must be manually enabled)
* Deep-iterate over properties in a class for serialization and UI generation
* Create class structures with values, that allow values of properties to be obtained
* Much more

### Can't Do:
* Generic Types. Reflector has very few generic types, as it massively complicated development. However, most times all it takes is a simple cast.
* Invoke methods that aren't getters or setters. This is because Reflector was originally planned to only support beans. This may change if popular demand exists.


## Getting Reflector
Like most of my projects, getting Reflector is very simple.
Add the repository https://jitpack.io to your build script, and add the dependency
`me.bristermitten:reflector:VERSION`. A copy-and-paste version can be found [here](https://jitpack.io/#knightzmc/reflector)