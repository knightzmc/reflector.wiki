Reflector is powered by Guice, however you do not necessarily have to use it. 
If you do use Guice, getting an instance of Reflector is as simple as `install(new ReflectorBindingModule()` in your Guice Module. The module can also be instantiated with an instance of `Options` for customising functionality. Reflector can then be injected into your classes.
If you don't use Guice, simply call `new Reflector()` or `new Reflector(Options)`. However, it's advised the instance stay a constant singleton as repeated instantiation will create new caches each time, rather than using previous ones, drastically slowing performance.

Anyway, let's begin.
There are two main objects in Reflector, and one main class. Let's go over each:
* **ClassStructure** - Wraps a class to provide most of Reflector's functionality. Similar to a JavaScript prototype. More information can be found in the Javadocs. A ClassStructure contains multiple properties
* **Property** - Wraps a field with an optional getter and/or setter. Values can be get or set. More information in Javadocs as previously.
* **Reflector** - The main class for Reflector. Provides lots of delegating methods for generating structures.

This is best to show with an example, so let's create a simple one. We'll use Lombok to handle some of the boilerplating

```java
@Data
@AllArgsConstructor
public class SimpleDataClass {
    private int age;
    private String name;
}
```

Here's our very simple data class. We have two fields, and Lombok's @Data and @AllArgsConstructor annotations generate an all-args constructor, getters, setters, toString, equals, hashCode, etc. This type of class, known as a Bean, is perfect for Reflector. Now, this doesn't do much on it's own, so let's put it through Reflector and see what we can do!

```java
public class Functionality {
    public static void main(String[] args) {
        Reflector reflector = new Reflector(); //create a new Reflector with default options
        SimpleDataClass data = new SimpleDataClass(3, "Timmy");
        ValuedClassStructure structure = reflector.getValuedStructure(data);
        structure.searchProperties().byName("Name").search().forEach(p -> {
            System.out.println(p.getValue()); //prints "Timmy"
        });
    }
}
```

A few things can be noted from this. Firstly, to get the property value, Reflector calls the Lombok generated `getName()`, NOT the field value of name. Next, look at `structure.searchProperties().byName("Name")`. Note that we use "Name" instead of the field name "name". This is a side effect of `NameDecider`, which transforms a field name into a user-friendly name. For example, "name" becomes "Name", "firstName" becomes "First Name", etc. This doesn't have to be the case, so let's customise Reflector! 
To do this, we use the `Options` class, which, fairly self-explanatively, defines various options for Reflector. We have a handy builder class for this, as all of `Options`' fields are final. 

Let's create a new `OptionsBuilder`
```java
new OptionsBuilder()
```
setting a custom `NameDecider`
```java
new OptionsBuilder().nameDecider(NameDecider.NoChange)
```
(`NameDecider.NoChange` is shorthand for `NameDecider.NoChangeNameDecider.class`)

and finally create our `Options`
```java
Options options = new OptionsBuilder().nameDecider(NameDecider.NoChange).build();
```
We can then pass this to Reflector
```java
Options options = new OptionsBuilder().nameDecider(NameDecider.NoChange).build();
Reflector reflector = new Reflector(options); //create a new Reflector with default options
SimpleDataClass data = new SimpleDataClass(3, "Timmy");
ValuedClassStructure structure = reflector.getValuedStructure(data);
structure.searchProperties().byName("name").search().forEach(p -> { 
    System.out.println(p.getValue()); //prints "Timmy"
});
```
We can now use the exact name "name", and "Name" won't find any properties.

Congratulations! You've used Reflector to find the value of a field, and configured it to match your needs.
What about something more complex?
In our next tutorial, we'll create a simple JSON serializer and deserializer with Reflector.