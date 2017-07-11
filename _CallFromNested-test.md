Check that calls from nested classes are considered.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td>ClassB.methodB1() </td><td align=right> ClassA or ClassA.Nested</td></tr>
</table>

```java
package callFromNested;

public class ClassA {

    class Nested {
        private int field;

        public Nested() {
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
        }

        void methodA1() {
            field++;
            field++;
            field++;
            field++;
            field++;
            field++;
            field++;
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
            ClassB.methodB1();
        }
    }
}
```

```java
package callFromNested;

public class ClassB {
    static void methodB1() {}
}
```