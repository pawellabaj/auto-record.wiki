AutoRecord generates nullability checks for record components by default. 
This means that all record components will be considered non-null by default, and an appropriate compact constructor will be generated. 

If you want to allow a recordComponent to be nullable, you can annotate the corresponding method in the interface with `javax.annotation.Nullable` annotation.

# Example interface and generated record

Here's an example interface:

```java
import pl.com.labaj.autorecord.AutoRecord;

import javax.annotation.Nullable;

@AutoRecord
interface Person {
    String name();
    int age();
    @Nullable String email();
}
```


Here's the corresponding generated record that demonstrates nullability checking:

```java
import pl.com.labaj.autorecord.GeneratedWithAutoRecord;
import javax.annotation.Nullable;
import javax.annotation.processing.Generated;

import static java.util.Objects.requireNonNull;

@Generated("pl.com.labaj.autorecord.AutoRecord")
@GeneratedWithAutoRecord
record PersonRecord(String name, int age, @Nullable String email) implements Person {
    PersonRecord {
        requireNonNull(name, "name must not be null");
    }
}
```

A compact constructor with nullability checking is generated. The `email()` method is annotated with `Nullable` annotation, hence `email` recordComponent could be `null`. 
The `age()` method returns a primitve type, so nullability check is not applied for `age` recordComponent