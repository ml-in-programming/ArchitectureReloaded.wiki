Checks that algorithms take into account global dependencies.
In this situation _ClassB.methodToMove_ and _ClassC.methodToMove_ depends on each other, and both depends on ClassA.method.
If you see only _ClassB.methodToMove_ you can't know to which class (_ClassA_ or _ClassC_) you should better move it. 


<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassB.methodToMove</td><td align=center>ClassA</td></tr>
<tr><td align=center>ClassC.methodToMove</td><td align=center>ClassA</td></tr>
</table>



```java
package triangularDependence;

public class ClassA {
    static void method() {
        Integer.parseInt("9");
    }

    void foo1() {
        method();
        foo3();
    }

    void foo2() {
        method();
        foo1();
    }

    void foo3() {
        method();
        foo2();
    }
}

```

```java
package triangularDependence;

public class ClassB {

    static void methodToMove() {
        ClassA.method();
        ClassA.method();
        ClassA.method();
        ClassA.method();
        ClassC.methodToMove();
        ClassC.methodToMove();
        ClassC.methodToMove();
        ClassC.methodToMove();
    }

    static void foo() {}
}
```

```java
package triangularDependence;

public class ClassC {

    static void methodToMove() {
        ClassA.method();
        ClassA.method();
        ClassA.method();
        ClassA.method();
        ClassB.methodToMove();
        ClassB.methodToMove();
        ClassB.methodToMove();
        ClassB.methodToMove();
    }

    static void foo() {}
}
```
