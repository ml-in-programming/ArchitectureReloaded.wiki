Check that the algorithms correctly process circular dependencies: _fooA_ calls _fooB_, _fooB_ calls _fooC_, _fooC_ calls _fooA_.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td>ClassB.fooB() </td><td align=center> ClassA</td></tr>
<tr><td>ClassC.fooC() </td><td align=center> ClassA</td></tr>
</table>

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>or</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td>ClassA.fooA() </td><td align=center> ClassB</td></tr>
<tr><td>ClassC.fooC() </td><td align=center> ClassB</td></tr>
</table>

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>or</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td>ClassA.fooA() </td><td align=center> ClassC</td></tr>
<tr><td>ClassB.fooB() </td><td align=center> ClassC</td></tr>
</table>


```java
package circularDependency;

public class ClassA {

    static void fooA() {
        ClassB.fooB();
        ClassB.fooB();
        ClassB.fooB();
        ClassB.fooB();
        ClassB.fooB();
        ClassB.fooB();
        ClassB.fooB();
    }
}

```

```java
package circularDependency;

public class ClassB {

    static void fooB() {
        ClassC.fooC();
        ClassC.fooC();
        ClassC.fooC();
        ClassC.fooC();
        ClassC.fooC();
        ClassC.fooC();
    }
}
```

```java
package circularDependency;

public class ClassC {

    static void fooC() {
        ClassA.fooA();
        ClassA.fooA();
        ClassA.fooA();
        ClassA.fooA();
        ClassA.fooA();
        ClassA.fooA();
    }
}

```