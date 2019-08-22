* **I'm adding more examples and documentation as time permits. If you have specific requests or questions, please ask! 
 :)**

EasyMoq is here helps to help us in writing unit-tests and integration tests for code which is based on IOC (dependencies are passed in the constructors).

Features:

1. Takes a class, mocks all of its dependencies (as taken in the constructor) recursively, and leaves us to write only the code that's really relevant to the our tests.
#### Example:
If we have the following classes and interfaces:
```csharp
public interface IInterface1
{
    string Method1();
}

public class Class1 : IInterface1
{
    public virtual string Method1()
    {
        return "Class1.Method1";
    }
}

public class Class2
{
    private readonly IInterface1 _class1;

    public Class2(IInterface1 class1)
    {
        _class1 = class1;
    }

    public virtual string Method1UsingClass1Method1()
    {
        return "Class2.Method1" + _class1.Method1();
    }
}

public interface IInterface3
{
    string UsingClass2Method1();
}
```

And we use them in a third class as follows:
```csharp
public class Class3 : IInterface3
{
    private readonly Class2 _class2;

    public Class3(Class2 class2)
    {
        _class2 = class2;
    }

    public string UsingClass2Method1()
    {
        return "Class3.UsingClass2Method1() = " + _class2.Method1UsingClass1Method1();
    }
}
```
Then normally, in order to test Class3, we would normally do the following:
```csharp
public void Test()
{
    var mockIInterface1 = new Mock<IInterface1>();
    var mockClass2 = new Mock<Class2>(mockIInterface1.Object);
    mockClass2.CallBase = true;

    mockIInterface1.Setup(x => x.Method1()).Returns("+test");

    var testedClass = new Class3(mockClass2.Object);

    var testResult = testedClass.UsingClass2Method1();

    testResult.Should().Be("Class3.UsingClass2Method1() = Class2.Method1+test");
}
```

**But instead, with this framework it will be 1 of two options:**

1)
```csharp
public class TestWithEasyMoq1 : BaseServiceTest<IInterface3, Class3>
{
    [Fact]
    public void Test()
    {
        GetRelatedMock<IInterface1>().Setup(x => x.Method1()).Returns("+test");

        var testResult = GetTestedService().UsingClass2Method1();
        testResult.Should().Be("Class3.UsingClass2Method1() = Class2.Method1+test");
    }
}
```
2)
```csharp
public class TestWithEasyMoq2
{
    [Fact]
    public void Test()
    {
        var mockBuilder = new MockBuilder<IInterface3, Class3>();
        mockBuilder.GetRelatedMock<IInterface1>().Setup(x => x.Method1()).Returns("+test");

        var testResult = mockBuilder.GetTestedService().UsingClass2Method1();
        testResult.Should().Be("Class3.UsingClass2Method1() = Class2.Method1+test");
    }
}
```
* **Notice the improvement in readability, as well as how this reduced the test from 7 lines to 3/4 lines... About half, and this was just with 2 dependencies.**

2.  Defaults to the original functionality of a mocked classes for each methods which is not mocked. This works when the dependency is a class (examples will added soon), or when the dependent interface was coupled with in implementing class. (See feature 4)
This enables us to easily test imperfect code, by defaultively leaving the original functionality intact.
3. Makes tests more flexible and durable by removing the need to change a test when a class signature is changed (like when ILogger or IMonitor is added to some constructor) unless that change is relevant to the test. (examples will added soon)
4. Gives the option to couple an interface with a class, and by that enable the use any of the class's original functionality through the tested class without mocking or creating anything. Any functionality which is mocked will still use the mock behavior, and any functionality which is not mocked will use the "base". (examples will added soon)
5. Provides a solution for mocking static dependencies with minimal code change. (will add an example of how to implement soon)
6. (NEW!!!) Added the IntegrationTestMockBuilder class which takes a container, and specific classes/interfaces to mock, and mocks only requested classes/interfaces, while using the normal behaviour of rest of the dependencies. This is intended for usage in integration tests, where we sometimes want to mock just one method which get changing data from the DB or calls an unreliable third party, but still test the rest of the process.