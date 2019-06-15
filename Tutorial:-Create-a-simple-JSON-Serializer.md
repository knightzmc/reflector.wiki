So far we've scanned properties to set and get values. This is all well and good, but a bit mundane. In this tutorial, we'll do something far more ambitious with Reflector - create a JSON Serializer.

To begin, we've created a very simple `JsonWriter` class to create JSON Strings, and a `JsonReader` class to read JSON Strings. It doesn't have any of the fancy features that fully fledged serializers do, but it's good enough for us.

Firstly, let's create a `JsonSerializer` class. This will be in charge of delegating all serialization and holds an instance of Reflector.

```java
public class JsonSerializer {
    private final Reflector reflector = new Reflector();

    public String toJson(Object o) {
        return null; //todo
    }

    public <T> T fromJson(String json, Class<T> type) {
        return null; //todo
    }
}
```

Obviously this does nothing (yet), so let's add some functionality. We'll start with writing, since that's easier. Most JSON libraries would iterate over the fields in the object's class and write the values. However, we're using Reflector, which drastically shortens this process!

**Step 1:** Get the Structure of the given object

```java
ValuedClassStructure structure = reflector.getValuedStructure(o);
```

**Step 2:** Create a JsonWriter
```java
JsonWriter writer = new JsonWriter();
writer.openObject(); //writes a '{'
```

**Step 3:** Write the object's properties!
```java
for (Property property : structure.getProperties()) {
    writer.name(property.getName());                 
    if (property.isSubTypeOf(String.class)) {        
        writer.value((String) property.getValue());  
    }                                                
    else if (property.isSubTypeOf(Number.class)) {   
        writer.value((Number) property.getValue());  
    }                                                
    else if (property.isSubTypeOf(Boolean.class)) {  
        writer.value((Boolean) property.getValue()); 
    } else {                                         
        writer.value("something"); //todo            
    }                                                
}
```

**Step 4:** Close the writer and return the JSON
```java
writer.closeObject();
return writer.toString();
```

Your full write() method should look like this:
```java
public String toJson(Object o) {
        ValuedClassStructure structure = reflector.getValuedStructure(o);
        JsonWriter writer = new JsonWriter();
        writer.openObject();

        for (Property property : structure.getProperties()) {
            writer.name(property.getName());
            if (property.isSubTypeOf(String.class)) {
                writer.value((String) property.getValue());
            } else if (property.isSubTypeOf(Number.class)) {
                writer.value((Number) property.getValue());
            } else if (property.isSubTypeOf(Boolean.class)) {
                writer.value((Boolean) property.getValue());
            } else {
                writer.value("something"); //todo
            }
        }
        writer.closeObject();
        return writer.complete();
    }
```

Now, while this works, this doesn't look very nice, and currently only supports Strings, Numbers, and Booleans - we should really do some refactoring. Let's extract methods for simple writing, and object writing
 
```java
private void writeProperty(Property property, JsonWriter writer) {       
    if (property.isComplexType()) writeComplexProperty(property, writer);
    else writeSimpleProperty(property, writer);                          
}                                                                        
                                                                         
private void writeSimpleProperty(Property property, JsonWriter writer) { 
                                                                         
}
                                                                         
private void writeComplexProperty(Property property, JsonWriter writer) {
                                                                         
}
```

That's an improvement. We've clearly separated functionality into individual methods, depending on the type of property.
Now, with simple properties, we will have to use if statements to find out the type, however Reflector provides an abstraction of simple types for us to use a switch statement with: `PropertyType`.
```java
private void writeSimpleProperty(Property property, JsonWriter writer) {  
    writer.name(property.getName());
    switch (property.getPropertyType()) {
        case NUMBER:
            break;
        case BOOLEAN:
            break;
        case CHARACTER:
            break;
        case STRING:
            break;
        default: //this will never happen
            break;
    }
}
```

Now all we need to do is add some writing and casting:

```java
private void writeSimpleProperty(Property property, JsonWriter writer) {
        writer.name(property.getName());
        switch (property.getPropertyType()) {
            case NUMBER:
                writer.value((Number) property.getValue());
                break;
            case BOOLEAN:
                writer.value((Boolean) property.getValue());
                break;
            case CHARACTER:
                writer.value(((Character) property.getValue()).toString());
                break;
            case STRING:
                writer.value((String) property.getValue());
                break;
            default: //this will never happen
                break;
        }
    }
```

Complex types (objects) are equally simple

```java
private void writeComplexProperty(Property property, JsonWriter writer) {
        writer.name(property.getName());

        if (property.getValue() == null) { //otherwise we'd write {}
            writer.writeNull();
            return;
        }

        writer.openObject();
        ValuedClassStructure structure = reflector.getValuedStructure(property.getValue()); //get a structure of the field value for recursion
        for (Property subProperty : structure.getProperties()) {
            writeProperty(subProperty, writer); //property could be complex or simple
        }
        writer.closeObject();
    }
```

Looks like we're done for writing! Let's reuse our previous `SimpleDataClass` and test the serialization. We've added a parent object to `SimpleDataClass` to showcase the recursive capabilities:
```java
    public static void main(String[] args) {
        SimpleDataClass simpleDataClass = new SimpleDataClass(2, "Child", new SimpleDataClass(3, "Parent", null));
        System.out.println(new JsonSerializer().toJson(simpleDataClass));
    }
```
prints `{"Age":2,"Name":"Child","Parent":{"Age":3,"Name":"Parent","Parent":null}}`

Looks good! This is valid JSON, so everything works as planned.

Now for the next challenge, reading. For our example, our data class must have a no-args constructor for initialization.
Once again, here's some simple steps, then we'll move to the more complex part:

**Step 1:** Get a structure and an empty class to read into
```java
ClassStructure structure = reflector.getStructure(type);
T t = reflector.construct(type).create(); //generic wrapper of calling structure.constructorFor().create()
JsonReader reader = new JsonReader(json);
```
Assuming the class has a no-args constructor, this should all work fine.
Now, here's the trick: Because Properties are essentially a wrapper for the Field class, they don't have to have values. We can set property values without them having a value, all we need is an object to set them on.
