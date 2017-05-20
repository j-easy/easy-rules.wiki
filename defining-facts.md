The `Facts` API is an abstraction of the set of facts rules should be checked against. Internally, `Facts` holds a `Set<String, Object>`, this means that:

* Facts are named and should have a unique name
* Any Java object can act as a fact

Here is an example of how to define facts:

```java
Facts facts = new Facts();
facts.add("rain", true);
```

Facts can be injected in rules condition and action methods using the `@Fact` annotation. In the following rule, the `rain` fact is injected in the `rain` parameter of the `itRains` method:

```java
@Rule
class WeatherRule {

    @Condition
    public boolean itRains(@Fact("rain") boolean rain) {
        return rain;
    }

    @Action
    public void takeAnUmbrella(Facts facts) {
        System.out.println("It rains, take an umbrella!");
        // can add/remove/modify facts
    }

}
```

Paramters of type `Facts` will get injected all known facts (like in the `takeAnUmbrella` action method).

If an injected fact is missing, the engine will throw a `RuntimeException` by default. You can change this behaviour by specifying the `skipOnMissingFact` parameter in order to silently skip the rule when a fact is missing.