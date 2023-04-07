AutoRecord provides two ways to customize the generation of records:


## Customizing a Single Record

You can customize the generation of a single record by using the `@AutoRecord.Options` annotation. 
This annotation can be used to specify various options that will affect how the record is generated. 
Here are options that can be customized:
* withBuilder - enable generation of a builder for the record; see [Builders](Record-Builder)
* memoizedHashCode - enable memoization of the `hashCode()` method; see [hashCode memoization](Memoization#hashcode-memoization)
* memoizedToString - enable memoization of the `toString()` method; see [toString memoization](Memoization#tostring-memoization)

If you enabled builder generation, you can customize it with `@RecordBuilder.Options` annotation.

For example, here is how you would customize a record generation to enable builder generation and memoization of the `hashCode()` and `toString()` methods. 
In addition, generated builder will use immutable collections during record creation.

```java
import pl.com.labaj.autorecord.AutoRecord;

@AutoRecord
@AutoRecord.Options(withBuilder = true, memoizedHashCode = true, memoizedToString = true)
@RecordBuilder.Options(useImmutableCollections = true)
interface Person {
    String name();
}
```

## Creating a Custom Annotation
If you need to apply the same customization options to multiple records, you can create a custom annotation that will be used instead of 
the `@AutoRecord` annotation. This can help reduce duplication and make it easier to maintain consistency across your codebase.

To create a custom annotation, you need to:
* annotate it with `@AutoRecord.Template` annotation
* place it in `pl.com.labaj.autorecord` package
* set its retention policy to `CLASS` or 
* set its target to `TYPE`

You can set `@AutoRecord.Options` and `@RecordBuilder.Options` applied to all generation triggered by the custom annotation.

Here is the example of custom annotation:
```java
package pl.com.labaj.autorecord;

import io.soabase.recordbuilder.core.RecordBuilder;

import java.lang.annotation.Retention;
import java.lang.annotation.Target;

import static java.lang.annotation.ElementType.TYPE;
import static java.lang.annotation.RetentionPolicy.SOURCE;

@Retention(SOURCE)
@Target(TYPE)
@AutoRecord.Template(
        recordOptions = @AutoRecord.Options(withBuilder = true, memoizedHashCode = true, memoizedToString = true),
        builderOptions = @RecordBuilder.Options(useImmutableCollections = true)
)
public @interface FullAutoRecordWithBuilderImmutableCollection {
}
```

Then, you can use this custom annotation instead of @AutoRecord on your record interfaces:

```java
import pl.com.labaj.autorecord.FullAutoRecordWithBuilderImmutableCollection;

@FullAutoRecordWithBuilderImmutableCollection
interface Person {
    String name();
}
```