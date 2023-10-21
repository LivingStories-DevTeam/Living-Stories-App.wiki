###  Single Source of Truth


The duplication of processed data in the application can lead to inconsistencies, so it should be avoided as much as possible.

In the example below, the fullName variable is calculated during object construction. Since this variable can always be derived using the name and surname variables, duplicating the data has caused issues. For instance, if a method like changeName is added to this class, and the fullName is not recalculated in this method, inconsistencies will occur.

```java
public class Person{
    private String name; 
    private String surname;
    private String fullname;

    public Person(String name, String surname){
        this.name = name;
        this.surname = surname; 
        this.fullname = name + " " + surname; 
    }
}
```
This usage should be modified as follows.
```java
public class Person{
    private String name; 
    private String surname;

    public Person(String name, String surname){
        this.name = name;
        this.surname = surname; 
    }

    public String getFullName(){
        return this.name + " " + this.surname; 
    }
}
```