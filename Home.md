AutoRecord - Java record source generator

## What is AutoRecord

AutoRecord is a code generator that helps you easily generate Java records.
It provides an easy way to avoid writing repetitive boilerplate code. It generates the code with features such as:
* [nullability](Nullability) checking
* generated [builder](Record-Builder) for the record
* [memoization](Memoization)
* [ignoring fields](Ignored-components) in `hashCode` and `equals` methods
* generated _common_ methods if the record has an [array component](Array-components)
* exclusion from [JaCoCo test coverage](JaCoCo-exclusion) analysis

Google [AutoValue](https://github.com/google/auto) has long been used as a way to work with _Value Classes_ in an easy way.
However, when Java [records](https://docs.oracle.com/en/java/javase/17/language/records.html) were introduced, they lacked some features that AutoValue had, such as nullability checking, builders, and memoization.
This is why AutoRecord was created.

## How to use AutoRecord

| :memo: Note                                                                                                                                             |
|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Below, we will illustrate a record without a generated builder. If you want to learn how to use builders, please go to [Builders](Record-Builder) page. |

Create your value class as an `interface`, with an accessor method for each desired property, and annotate it with `@AutoValue` annotation:

```java
import static java.util.Objects.requireNonNull;

import java.lang.String;
import javax.annotation.processing.Generated;
import pl.com.labaj.autorecord.GeneratedWithAutoRecord;

@Generated("pl.com.labaj.autorecord.AutoRecord")
@GeneratedWithAutoRecord
record PersonRecord(String name, int age) implements Person {
    PersonRecord {
        requireNonNull(name, () -> "name must not be null");
    }
}
```

AutoRecord will then generate a Java `record` that implements your interface. The constructor parameters correspond, in order, to the interface methods:

```java
import static java.util.Objects.requireNonNull;

import java.lang.String;
import javax.annotation.processing.Generated;

@Generated("pl.com.labaj.autorecord.AutoRecord")
record PersonRecord(String name, int age) implements Person {
  PersonRecord {
    requireNonNull(name, () -> "name must not be null");
  }
}
```

You can create the record instance with canonical constructor then:

```java
PersonRecord person = new PersonRecord("Joe", 25);
```

It is recommended to provide a factory method in your interface to make it easier to create instances of your record. 
This method should have a clear and descriptive name and take all required parameters for creating an instance of the record. 
Here is an example of what this might look like:

```java
import pl.com.labaj.autorecord.AutoRecord;

@AutoRecord
interface Person {
    String name();
    int age();

    static PersonRecord create(String name, int age) {
        return new PersonRecord(name, age);
    }
}
```

## Getting started

### Maven

Add the following dependency to your `pom.xml` file:

```xml
<dependency>
    <groupId>pl.com.labaj</groupId>
    <artifactId>auto-record</artifactId>
    <version>${auto-record.version}</version>
</dependency>
```

### Gradle

Declare the following dependency in your `build.gradle` script:

```groovy
dependencies {
    annotationProcessor 'pl.com.labaj:auto-record:${autoRecordVersion}'
}
```

### IDE

Depending on your IDE you are likely to need to enable Annotation Processing in your IDE settings.