
# Syringe: Getting Started

Syringe is a very lightweight dependency injection (Jar is right around 5 kb) framework and is very simple to use. In order to make your class injectable, it will need the @Module annotation, provided in the package.

```java
package com.sample.project;

@Module
public class A {
     //methods and properties
}
``` 

At this moment, Syringe only supports field injection. It may or may not always be that way. In order for you class to be injectable, you will need two things: 1. The class that is injecting class A must also be annotated with @Module. 2. The injected field will need an @Injectable annotation (also provided in the Syringe package). I.e

```java
package com.sample.project;

@Module
public class B {
    @Injectable
    private A a;
} 
```

Then to call a class that is annotated with @Module and to inject all of its dependencies, you will first need to register its package by using the static method registerPackage. registerPackage takes only one argument that is the string value of the requested package, and it returns a new instance of Syringe, once it verifies that the package exists.

```java
Syringe syringe = Syringe.registerPackage("com.sample.project");
```

Now, you can call the class B and all of its dependencies will be resolved, using getClassInstance. getClassInstance takes in one argument which is a Class, and it returns the class' type.

```java
B b = syringe.getClassInstance(B.class);
```

Note: at this point, Syringe's two public methods, registerPackage and getClassInstance throw generic Exceptions. This will probably be changed in future releases.
