
Notes on benchmarking. 

This is more notebook than docs.

I have been benchmarking different aspect of Boon and improving them.

I did this for JSON (now faster than Jackson and GSON). I did this String parsing (now faster than JDK string parsing). And now I am looking at path expressions.

```java



    @GenerateMicroBenchmark
    @OutputTimeUnit(TimeUnit.SECONDS)
    public void employeeExtractionBenchBoon(BlackHole bh) throws Exception {
        bh.consume(employeeExtractionBoon());
    }

    private Object employeeExtractionBoon() {
         return  atIndex(departments, "this.employees");
    }

    @GenerateMicroBenchmark
    @OutputTimeUnit(TimeUnit.SECONDS)
    public void employeeExtractionBenchJava(BlackHole bh) throws Exception {
        bh.consume(employeeExtractionJava());
    }

    private Object employeeExtractionJava() {

        List<Employee> employees = new ArrayList();

        for (Department department : departments) {
            employees.addAll(department.employees);
        }
        return employees;
    }


```

I am using JMH and as you can see from above. I am just using two ways to iterate through a list and extract employees from departments. There are only four departments so this might not be the best way to test. 

Here are the initial results:

```java
Benchmark                                          Mode Thr     Count  Sec         Mean   Mean error    Units
o.b.PathExpression.employeeExtractionBenchBoon    thrpt   8         5    1  3192132.090   164404.276    ops/s
o.b.PathExpression.employeeExtractionBenchJava    thrpt   8         5    1 54021283.153 21598841.289    ops/s
```

The time difference between plain java and the Boon expression is 15x. It is 15 times faster to use plain Java. 16.9 to be exact. Next I will start up visualvm and see where Boon is spending its time.

According to jvisualvm profiler Boon is spending most of its time in Conversions.unifyList.
Then getFieldValues, and then getPropertyValues. With Conversions.unifyList is the far lead.

I actually did not think it would call unifyList is this use case.

jvisualvm tells a different story. It says unifyList, splitByCharsNoneEmpty are about equal in time. The Str.splitByCharsNoneEmpty made the list, but not by much.


