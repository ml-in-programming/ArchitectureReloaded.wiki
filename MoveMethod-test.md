Simple test, where static method from one class call methods from another class.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassB.methodB1()</td><td align=center>ClassA</td></tr>
</table>



```java
package moveMethod;

public class ClassA {
    static int attributeA1;
    static int attributeA2;

    static void methodA1() {
        attributeA1 = 0;
        methodA2();
    }

    static void methodA2() {
        attributeA2 = 0;
        attributeA1 = 0;
    }

    static void methodA3() {
        attributeA1 = 0;
        attributeA2 = 0;
        methodA1();
        methodA2();
    }
}
```

```java
package moveMethod;

public class ClassB {
    static int attributeB1;
    static int attributeB2;

    static void methodB1() {
        ClassA.attributeA1 = 0;
        ClassA.attributeA2 = 0;
        ClassA.methodA1();
    }

    static void methodB2() {
        attributeB1 = 0;
        attributeB2 = 0;
    }

    static void methodB3() {
        attributeB1 = 0;
        methodB1();
        methodB2();
    }
}

```