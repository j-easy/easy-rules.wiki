This tutorial shows an example of how to use the `InferenceRulesEngine`. We would like to implement a simple air conditioning system:
Given the temperature as a fact, the system should cool the air until a certain degree.

To implement this requirement, we will use the following rule:

```java
@Rule(name = "air conditioning rule", description = "if it is hot, decrease temperature" )
public class AirConditioningRule {

    @Condition
    public boolean isItHot(@Fact("temperature") int temperature) {
        return temperature > 25;
    }

    @Action
    public void coolAir(Facts facts) {
        System.out.println("It is hot! cooling air..");
        Integer temperature = (Integer) facts.get("temperature");
        facts.put("temperature", temperature - 1);
    }

}
```

In this example, we consider 25 as the threshold for "hot".
Now let's create a `InferenceRulesEngine` to fire this rule:

```java
public class Launcher {

    public static void main(String[] args) {
        // define facts
        Facts facts = new Facts();
        facts.put("temperature", 30);

        // define rules
        AirConditioningRule airConditioningRule = new AirConditioningRule();
        Rules rules = new Rules();
        rules.register(airConditioningRule);

        // fire rules on known facts
        RulesEngine rulesEngine = new InferenceRulesEngine();
        rulesEngine.fire(rules, facts);
    }

}
```

To run this tutorial, you can follow these instructions:

```
$ git clone https://github.com/j-easy/easy-rules.git
$ cd easy-rules
$ mvn install
$ cd easy-rules-tutorials
$ mvn exec:java -P runAircoTutorial
```

You should see the following output:


```
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 30 }
}
INFO org.jeasy.rules.core.DefaultRuleListener - Rules evaluation started
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' triggered
It is hot! cooling air..
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' performed successfully
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 29 }
}
INFO org.jeasy.rules.core.DefaultRuleListener - Rules evaluation started
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' triggered
It is hot! cooling air..
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' performed successfully
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 28 }
}
INFO org.jeasy.rules.core.DefaultRuleListener - Rules evaluation started
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' triggered
It is hot! cooling air..
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' performed successfully
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 27 }
}
INFO org.jeasy.rules.core.DefaultRuleListener - Rules evaluation started
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' triggered
It is hot! cooling air..
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' performed successfully
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 26 }
}
INFO org.jeasy.rules.core.DefaultRuleListener - Rules evaluation started
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' triggered
It is hot! cooling air..
INFO org.jeasy.rules.core.DefaultRuleListener - Rule 'air conditioning rule' performed successfully
INFO org.jeasy.rules.core.InferenceRulesEngine - Selecting candidate rules based on the following Facts {
   Fact { temperature : 25 }
}
INFO org.jeasy.rules.core.InferenceRulesEngine - No candidate rules found for Facts {
   Fact { temperature : 25 }
}
```

As you can see, the `InferenceRulesEngine` will continuously select and fire candidate rules until no more rules are applicable.
If we used a `DefaultRulesEngine` instead, only the first run would have been executed and the temperature would have been kept at 29.