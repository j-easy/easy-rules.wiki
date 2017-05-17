This tutorial implements the FizzBuzz application with Easy Rules.
FizzBuzz is a simple application that requires to count from 1 to 100 and:

* print "fizz" if the number is multiple of 5
* print "buzz" if the number is multiple of 7
* print "fizzbuzz" if the number is multiple of 5 and 7
* print the number itself otherwise

Here is a FizzBuzz example from [Java Examples in a Nutshell](http://examples.oreilly.com/jenut/FizzBuzz.java) book :

```java
public class FizzBuzz {
  public static void main(String[] args) {
    for(int i = 1; i <= 100; i++) {
      if (((i % 5) == 0) && ((i % 7) == 0))
        System.out.print("fizzbuzz");
      else if ((i % 5) == 0) System.out.print("fizz");
      else if ((i % 7) == 0) System.out.print("buzz");
      else System.out.print(i);
      System.out.println();
    }
    System.out.println();
  }
}
```

We will write one rule for each requirement:

```java
@Rule
public class FizzRule {

    private int input;

    @Condition
    public boolean isFizz() {
        return input % 5 == 0;
    }

    @Action
    public void printFizz() {
        System.out.print("fizz");
    }

    public void setInput(int input) {
        this.input = input;
    }

    @Priority
    public int getPriority() {
        return 1;
    }
}
```


```java
@Rule
public class BuzzRule {

    private int input;

    @Condition
    public boolean isBuzz() {
        return input % 7 == 0;
    }

    @Action
    public void printBuzz() {
        System.out.print("buzz");
    }

    public void setInput(int input) {
        this.input = input;
    }

    @Priority
    public int getPriority() {
        return 2;
    }
}
```


```java
public class FizzBuzzRule extends CompositeRule {

    public FizzBuzzRule(Object... rules) {
        for (Object rule : rules) {
            addRule(rule);
        }
    }

    @Override
    public int getPriority() {
        return 0;
    }
}
```



```java
@Rule
public class NonFizzBuzzRule {

    private int input;

    @Condition
    public boolean isNotFizzNorBuzz() {
        // can return true here
        return input % 5 != 0 || input % 7 != 0;
    }

    @Action
    public void printInput() {
        System.out.print(input);
    }

    public void setInput(int input) {
        this.input = input;
    }

    @Priority
    public int getPriority() {
        return 3;
    }
}
```

Here are some explanations of these rules:

* `FizzRule` and `BuzzRule` are straightforward, they check if the input is fizz or buzz and print the result
* `FizzBuzzRule` is composite rule. We will create it with two composing rules: `FizzRule` and `BuzzRule`
* `NonFizzBuzzRule` is for numbers that are not fizz nor buzz.

Note that we've set priorities so that rules are fired in the same order as the example from **Java Examples in a Nutshell**.

Then, we have to register these rules in a Easy Rules engine and launch the tutorial with the following class:

```java
public class FizzBuzzWithEasyRules {

    public static void main(String[] args) {

        // create rules engine
        RulesEngine fizzBuzzEngine =
         RulesEngineBuilder.aNewRulesEngine()
                .withSkipOnFirstAppliedRule(true)
                .withSilentMode(true)
                .build();

        // create rules
        FizzRule fizzRule = new FizzRule();
        BuzzRule buzzRule = new BuzzRule();
        FizzBuzzRule fizzBuzzRule
            = new FizzBuzzRule(fizzRule, buzzRule);
        NonFizzBuzzRule nonFizzBuzzRule = new NonFizzBuzzRule();

        // register rules
        fizzBuzzEngine.registerRule(fizzRule);
        fizzBuzzEngine.registerRule(buzzRule);
        fizzBuzzEngine.registerRule(fizzBuzzRule);
        fizzBuzzEngine.registerRule(nonFizzBuzzRule);

        // fire rules
        for (int i = 1; i <= 100; i++) {
            fizzRule.setInput(i);
            buzzRule.setInput(i);
            nonFizzBuzzRule.setInput(i);
            fizzBuzzEngine.fireRules();
            System.out.println();
        }
    }
}
```

Note that we have set the `skipOnFirstAppliedRule` parameter to skip subsequent rules whenever a rule is applied.

To run this tutorial, you can follow these instructions:

```
$ git clone https://github.com/EasyRules/easyrules-tutorials.git
$ cd easyrules-tutorials
$ mvn install exec:java -P runFizzBuzzTutorial
```

You should get the following output:

```
1
2
3
4
fizz
6
buzz
8
9
fizz
11
12
13
buzz
fizz
16
17
18
19
fizz
buzz
22
23
24
fizz
26
27
buzz
29
fizz
31
32
33
34
fizzbuzz
36
37
38
39
fizz
41
buzz
43
44
fizz
46
47
48
buzz
fizz
51
52
53
54
fizz
buzz
57
58
59
fizz
61
62
buzz
64
fizz
66
67
68
69
fizzbuzz
71
72
73
74
fizz
76
buzz
78
79
fizz
81
82
83
buzz
fizz
86
87
88
89
fizz
buzz
92
93
94
fizz
96
97
buzz
99
fizz
```

## Conclusion

In this tutorial, you have seen how to create rules, compose them and fire them in a particular order.

Easy Rules implementation of FizzBuzz my appear an overkill compared to the naive solution. This is true!
Don't use Easy Rules to implement FizzBuzz application. We have used it here for demonstration purpose.

But when you start to have dozen of business rules, a naive solution with multiple nested if/then/else statements will
quickly become hard to read, understand, test and maintain.
With Easy Rules, you can design rules to do one thing (and do it well), that are easy to read, understand, unit test and compose.