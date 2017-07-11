Checks that algorithms consider not only call-expressions, but refereces (like _ClassA::methodA1_) too.

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>Expected refactorings</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassA.doSomething1()</td><td align=center>ClassB</td></tr>
<tr><td align=center>ClassA.doSomething2()</td><td align=center>ClassB</td></tr>
</table>

<table border=0 cellspacing=0 cellpadding=0>
<caption><strong>or</caption>
<tr><th>Member</th><th>Move to</th></tr>
<tr><td align=center>ClassB.mainF()</td><td align=center>ClassA</td></tr>
</table>



```java
package referencesOnly;

public class ClassA {
    static Object doSomething1(Object o) {
        return "result";
    }

    static Object doSomething2(Object o) {
        return "result";
    }
}


```

```java
package referencesOnly;

import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.stream.Collectors;

public class ClassB {
    public void mainF() {
        List<Object> list = new ArrayList<>().stream()
                .map(ClassA::doSomething1)
                .map(ClassA::doSomething1)
                .map(ClassA::doSomething1)
                .map(ClassA::doSomething1)
                .collect(Collectors.toList());
        Function<Object, Object> myFunction = ClassA::doSomething2;
        myFunction = ClassA::doSomething2;
        myFunction = ClassA::doSomething2;
        myFunction = ClassA::doSomething2;
    }

    static void foo() {}
}

```