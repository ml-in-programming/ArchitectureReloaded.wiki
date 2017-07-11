Check that the algorithms don't try to move abstract methods.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>-</td><td align=center>-</td></tr>
</table>



```java
package dontMoveAbstract;

public abstract class ClassA {

    abstract void foo();
}

```

```java
package dontMoveAbstract;

public class ClassB {

    public void doSomething(ClassA a) {
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
    }

    public void doSomething2(ClassA a) {
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
        a.foo();
    }
}
```