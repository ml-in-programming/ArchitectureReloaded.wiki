Checks, that algorithms can move method even if method referenced from current class. 
In this situation _methodA1_ is called once from _ClassA_, and a lot of times from _ClassB_. 
So it's good idea to move it to _ClassB_.
<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassA.methodA1()</td><td align=center>ClassB</td></tr>
</table>



```java
package priority;

public class ClassA {
    static void methodA1() {
    }

    static void methodA2() {
        methodA1();
        methodA3();
        methodA4();
    }

    static void methodA3() {
        methodA2();
        methodA2();
    }

    static void methodA4() {
        methodA2();
        methodA3();
    }
}

```

```java
package priority;

public class ClassB {

    static void methodB1() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        methodB2();
        methodB3();
        methodB4();
    }

    static void methodB2() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        methodB2();
        methodB2();
        methodB1();
    }

    static void methodB3() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        methodB2();
        methodB1();
        methodB5();
    }

    static void methodB4() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        methodB2();
        methodB1();
        methodB5();
    }

    static void methodB5() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        methodB2();
        methodB1();
        methodB4();
    }
}

```