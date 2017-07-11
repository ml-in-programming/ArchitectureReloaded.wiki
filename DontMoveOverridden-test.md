Check that algorithms don't try to move methods which override methods from super class.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>- </td><td align=center>-</td></tr>
</table>


```java
package dontMoveOverridden;

import java.util.Comparator;

public class ClassA implements Comparator<Integer> {

    public int compare(Integer o1, Integer o2) {
        return o1.hashCode() - o2.hashCode();
    }
}

```

```java
package dontMoveOverridden;

public class ClassB {

    final ClassA a = new ClassA();

    void methodB1() {
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
    }

    void methodB2() {
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
        a.compare(0, 1);
    }
}

```