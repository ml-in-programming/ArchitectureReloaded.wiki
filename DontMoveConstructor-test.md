Check that the algorithms don't try to move constructors.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>-</td><td align=center>-</td></tr>
</table>



```java
package dontMoveConstructor;

public class ClassA {
    final int c;
    public ClassA() {
        c = 0;
    }
}


```

```java
package dontMoveConstructor;

public class ClassB {
    static void methodB1() {
        ClassA a = new ClassA();
        ClassA b = new ClassA();
        ClassA c = new ClassA();
        ClassA d = new ClassA();
        a.equals(b);
        c.equals(d);
    }

    static void methodB2() {
        ClassA a = new ClassA();
        ClassA b = new ClassA();
        ClassA c = new ClassA();
        ClassA d = new ClassA();
        a.equals(b);
        c.equals(d);
    }
}

```