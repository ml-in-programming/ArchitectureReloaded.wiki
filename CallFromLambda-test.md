Checks that algorithms consider call-expressions in lambda expressions. Two possible variants of refactoring can be. It is similar to ReferencesOnly test case, but all references are changed to lambdas.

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
package callFromLambda;

public class ClassA {
    private final static int CONST = 19;

    static int doSomething1() {
        return 25 + CONST;
    }

    static int doSomething2(Object o) {
        return 21;
    }
}
```

```java
package callFromLambda;

import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.function.Function;
import java.util.stream.Collectors;

public class ClassB {
    public void mainF() {
        int n = 100;
        ArrayList<Integer> arrayRandom = new ArrayList<Integer>(n);

        Random rand = new Random();
        rand.setSeed(System.currentTimeMillis());
        for (int i=0; i < n; i++)
        {
            Integer r = rand.nextInt();
            arrayRandom.add(r);
        }

        List<Object> list = arrayRandom.stream().
                filter(integer -> ClassA.doSomething2(integer) <= integer && integer <= ClassA.doSomething1()).
                collect(Collectors.toList());
        Function<Object, Integer> sumFunction = o -> ClassA.doSomething1() + ClassA.doSomething2(o);
        int sum = sumFunction.apply(22);
        sumFunction = o -> ClassA.doSomething1() + ClassA.doSomething2(o);
        sumFunction = o -> ClassA.doSomething1() + ClassA.doSomething2(o);
        sumFunction = o -> ClassA.doSomething1() + ClassA.doSomething2(o);
    }

    static void foo() {}
}
```