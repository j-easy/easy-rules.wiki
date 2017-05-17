In this tutorial, we have a shop application and we would like to implement the following requirement: deny children from buying alcohol.
The minimum legal age to be considered as adult is 18. The shop customers are represented by the _Person_ class:

```java
public class Person {
    private String name;
    private int age;
    private boolean adult;
    //getters and setters omitted
}
```

We will define the following rules:

* Rule 1: should operate an a `Person` instance, check that the person age is greater than 18 and set the adult flag.
* Rule 2: should operate an a `Person` instance, check that the person is adult and deny children (ie, non adult) from buying alcohol.

Rule 1 should be fired **_before_** rule 2. We will set rule 1 priority to 1 and rule 2 priority to 2 so that Easy Rules engine fire them in this order.

First, let's create a class for rule 1:

```java
public class AgeRule extends BasicRule {

    private static final int ADULT_AGE = 18;

    private Person person;

    public AgeRule(Person person) {
        super("AgeRule",
              "Check if person's age is > 18 and
               marks the person as adult", 1);
        this.person = person;
    }

    @Override
    public boolean evaluate() {
        return person.getAge() > ADULT_AGE;
    }

    @Override
    public void execute() {
        person.setAdult(true);
        System.out.printf("Person %s has been marked as adult",
                            person.getName());
    }
    
}
```

As required, this rule class operates on a person that is passed at construction time.

The `evaluate` method checks if the person's age is greater than 18.

The `execute` will mark the person as adult by setting the `adult` flag.

Finally, the third constructor argument which represents the rule priority is set to 1 to tells Easy Rules engine to fire this rule in first order.

Now, let's create a class for rule 2:

```java
public class AlcoholRule extends BasicRule {

    private Person person;

    public AlcoholRule(Person person) {
        super("AlcoholRule", 
              "Children are not allowed to buy alcohol",
               2);
        this.person = person;
    }

    @Condition
    public boolean evaluate() {
        return !person.isAdult();
    }

    @Action
    public void execute(){
        System.out.printf("Shop: Sorry %s,
                you are not allowed to buy alcohol",
                 person.getName());
    }

}
```

As for rule 1, the class operates on a person instance and prints the denial message for children.

To launch the tutorial, we will use the following class:

```java
public class Launcher {

    public static void main(String[] args) {
        //create a person instance
        Person tom = new Person("Tom", 14);
        System.out.println("Tom:
                Hi! can I have some Vodka please?");

        //create a rules engine
        RulesEngine rulesEngine = aNewRulesEngine()
                .named("shop rules engine")
                .build();

        //register rules
        rulesEngine.registerRule(new AgeRule(tom));
        rulesEngine.registerRule(new AlcoholRule(tom));

        //fire rules
        rulesEngine.fireRules();
    }

}
```

To run the tutorial, please follow these instructions:

```
$ git clone https://github.com/EasyRules/easyrules-tutorials.git
$ cd easyrules-tutorials
$ mvn install exec:java -P runShopTutorialPart1
```

You should get the following output:

```
Tom: Hi! can I have some Vodka please?
INFO: Rule alcoholRule triggered.
Shop: Sorry Tom, you are not allowed to buy alcohol
INFO: Rule alcoholRule performed successfully.
```

As expected, since Tom's age is under 18, he has not been allowed to buy alcohol.