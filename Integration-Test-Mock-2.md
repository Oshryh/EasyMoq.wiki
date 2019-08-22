## CoupleInterfaceWithClass functionality example

#### A couple of interesting thing are happening in this example:
1. Whenever a method was not specifically mocked (with the Setup method), the instance from the container will be used.
2. Even if one method is mocked, and another method in the same class is not, the one which was not mocked will run as it normally would, as long as the **CoupleInterfaceWithClass** method is used (if the mocked dependency is an interface).

If we have the following classes and interfaces:
```csharp
    public interface ILoggerClass
{
    string LogMessage();
}

public class LoggerClass : ILoggerClass
{
    public string LogMessage()
    {
        return "Logged a message";
    }
}

public interface IExternalSupplierClass
{
    string GetDataFromUnreliableSupplier();
}

class ExternalSupplierClass : IExternalSupplierClass
{
    public string GetDataFromUnreliableSupplier()
    {
        return "Get data from unreliable supplier.";
    }
}

public class DbProviderClass
{
    public string GetOtherDataFromDb()
    {
        return "Other data from DB";
    }

    public string GetDataFromDb()
    {
        return "Data from DB";
    }
}

public interface IInternalLogicClass
{
    string GetInfoFromExternalSupplierAndDb();
}

class InternalLogicClass : IInternalLogicClass
{
    private readonly IExternalSupplierClass _externalSupplier;
    private readonly DbProviderClass _dbProvider;

    public InternalLogicClass(IExternalSupplierClass externalSupplier, DbProviderClass dbProvider)
    {
        _externalSupplier = externalSupplier;
        _dbProvider = dbProvider;
    }

    public string GetInfoFromExternalSupplierAndDb()
    {
        return _externalSupplier.GetDataFromUnreliableSupplier() + _dbProvider.GetDataFromDb();
    }
}

public interface ITestIntegrationApp
{
    string DoStuffWithServices();
}

public class TestIntegrationApp : ITestIntegrationApp
{
    private readonly DbProviderClass _dbProvider;
    private readonly IInternalLogicClass _internalLogic;
    private readonly ILoggerClass _logger;

    public TestIntegrationApp(DbProviderClass dbProvider, IInternalLogicClass internalLogic, ILoggerClass logger)
    {
        _dbProvider = dbProvider;
        _internalLogic = internalLogic;
        _logger = logger;
    }

    public string DoStuffWithServices()
    {
        return _logger.LogMessage()
                + _internalLogic.GetInfoFromExternalSupplierAndDb()
                + _dbProvider.GetOtherDataFromDb();
    }
}
```
And we have the following installer:
```csharp
public class Installer : IWindsorInstaller
{
    public void Install(IWindsorContainer container, IConfigurationStore store)
    {
        container.Register(
            Component.For<DbProviderClass>(),
            Component.For<IExternalSupplierClass>().ImplementedBy<ExternalSupplierClass>(),
            Component.For<IInternalLogicClass>().ImplementedBy<InternalLogicClass>(),
            Component.For<ITestIntegrationApp>().ImplementedBy<TestIntegrationApp>(),
            Component.For<ILoggerClass>().ImplementedBy<LoggerClass>()
        );
    }
}
```
We can do the following, and it works perfectly:
```csharp
[Fact]
public void Test2()
{
    using (var container = new WindsorContainer())
    {
        container.Install(new Installer());
        using (var integrationTestMockBuilder = new IntegrationTestMockBuilder<ITestIntegrationApp, TestIntegrationApp>(container,
            typeof(IExternalSupplierClass), typeof(ILoggerClass)))
        {
            integrationTestMockBuilder.TestConfiguration.CoupleInterfaceWithClass<ILoggerClass, LoggerClass>();

            var mockDataFromSupplier = "Mock data from supplier";

            integrationTestMockBuilder.GetRelatedMock<IExternalSupplierClass>()
                .Setup(x => x.GetDataFromUnreliableSupplier()).Returns(() => mockDataFromSupplier);

            var expectedResult = "Logged a message" + mockDataFromSupplier + "Data from DB" + "Other data from DB";

            var result = integrationTestMockBuilder.GetTestedService().DoStuffWithServices();
            result.Should().Be(expectedResult);
        }
    }
}
```

