Checks that algorithms move methods with their dependencies. 
In this situation _methodB1_ depends on _methodB2_, which has no dependencies except _methodB1_.
So it's good idea to move them together.


<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassB.methodB1()</td><td align=center>ClassA</td></tr>
<tr><td align=center>ClassB.methodB1()</td><td align=center>ClassA</td></tr>
</table>



```java
package moveTogether;

public class ClassA {
    static int attributeA1;
    static int attributeA2;

    static void methodA1() {
        attributeA1 = 0;
        methodA2();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }

    static void methodA2() {
        attributeA2 = 0;
        attributeA1 = 0;
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }

    static void methodA3() {
        attributeA1 = 0;
        attributeA2 = 0;
        methodA1();
        methodA2();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }

    static void methodA4() {
        attributeA2 = 0;
        attributeA1 = 0;
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }

    static void methodA5() {
        attributeA1 = 0;
        attributeA2 = 0;
        methodA1();
        methodA2();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }
}


```

```java
package moveTogether;

public class ClassB {
    static int attributeB1;
    static int attributeB2;

    static void methodB1() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();

        ClassA.methodA2();
        ClassA.methodA2();
        ClassA.methodA2();
        ClassA.methodA2();
        methodB2();
        methodB2();
        methodB2();
        methodB2();
        methodB2();
        methodB2();
        methodB2();
        methodB2();
    }

    static void methodB2() {
        methodB1();
        methodB1();
        methodB1();
        methodB1();
        methodB1();
        methodB1();
        methodB1();
        methodB1();
    }

    static void methodB3() {
        attributeB1 = 0;
        attributeB1 = 0;
    }
}

```