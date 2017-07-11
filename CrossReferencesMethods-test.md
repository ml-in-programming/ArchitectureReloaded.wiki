Check that the algorithms will not make mutually exclusive optimization. 
In this situation move _methodA1_ to _ClassB_ is good idea, also move _methodB1_ to _ClassA_ is good idea, but do both movement at once is bad idea.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassA.methodA1()</td><td align=center> ClassB</td></tr>
</table>

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>or</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassB.methodB1()</td><td align=center> ClassA</td></tr>
</table>

```java
package crossReferencesMethods;

public class ClassA {
    static void methodA1() {
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
        ClassB.methodB1();
    }
}
```

```java
package crossReferencesMethods;

public class ClassB {
    static void methodB1() {
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
        ClassA.methodA1();
    }
}
```