Checks that recursive calls doesn't prevent to move method

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassA.methodA1</td><td align=center>ClassB</td></tr>
</table>



```java
package recursiveMethod;

public class ClassA {

    static void methodA1() {
        methodA1();
        methodA1();
        methodA1();
        methodA1();
        methodA1();
        methodA1();
        ClassB.methodB2();
        ClassB.methodB2();
        ClassB.methodB2();
        ClassB.methodB2();
    }

    static void foo() {}
}


```

```java
package recursiveMethod;

public class ClassB {
    static int attributeB1;
    static int attributeB2;

    static void methodB1() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
    }

    static void methodB2() {
        attributeB1 = 0;
        attributeB2 = 0;
        methodB1();
        methodB1();
        methodB1();
    }

    static void methodB3() {
        attributeB1 = 0;
        methodB1();
        methodB1();
        methodB1();
        methodB2();
        methodB2();
    }
}

```