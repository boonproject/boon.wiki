Boon gets some inspiration from Groovy and Python when dealing with maps.
It addition to adding slice notation and such. Boon has first class support for converting between Maps, List, JSON and Java objects.

Let me explain the best way I know how by showing you some code:

Let's say you have an Employee class like so: 

```
    public static Class<Employee> employee = Employee.class;

    public static class Employee {
        String name;
        int age;
        Employee boss;

        List<Employee> reports;

        public Employee( String name, int age ) {
            this.name = name;
            this.age = age;
        }

        public Employee( String name, int age, Employee boss ) {
            this.name = name;
            this.age = age;
            this.boss = boss;
        }


        public Employee( String name, int age, Employee boss, List<Employee> reports ) {
            this.name = name;
            this.age = age;
            this.boss = boss;
            this.reports = reports;
        }

        @Override
        public String toString() {
            return "Employee{" +
                    "name='" + name + '\'' +
                    ", age=" + age +
                    ", boss=" + (boss == null ? "executive" : boss) +
                    ", reports=" + reports +
                    '}';
        }
    }

```