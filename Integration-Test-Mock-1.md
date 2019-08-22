## One method mocked and one running normally in the same class

If we have the following classes and interfaces:
```csharp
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

        public TestIntegrationApp(DbProviderClass dbProvider, IInternalLogicClass internalLogic)
        {
            _dbProvider = dbProvider;
            _internalLogic = internalLogic;
        }

        public string DoStuffWithServices()
        {
            return _internalLogic.GetInfoFromExternalSupplierAndDb()
                   + _dbProvider.GetOtherDataFromDb();
        }
    }
```
And we have the following installer:
```csharp
using Castle.MicroKernel.Registration;
using Castle.MicroKernel.SubSystems.Configuration;
using Castle.Windsor;

namespace EasyMoq.Examples.Example2_IntegrationTestMock_OneMethodMockedAnd1RunningNormally
{
    public class Installer : IWindsorInstaller
    {
        public void Install(IWindsorContainer container, IConfigurationStore store)
        {
            container.Register(
                Component.For<DbProviderClass>(),
                Component.For<IExternalSupplierClass>().ImplementedBy<ExternalSupplierClass>(),
                Component.For<IInternalLogicClass>().ImplementedBy<InternalLogicClass>(),
                Component.For<ITestIntegrationApp>().ImplementedBy<TestIntegrationApp>()
            );
        }
    }
} 

```
We can do the following, and it works perfectly:
```csharp
using Castle.Windsor;
using FluentAssertions;
using Xunit;

namespace EasyMoq.Examples.Example2_IntegrationTestMock_OneMethodMockedAnd1RunningNormally
{
    public class IntegrationTestMockBuilderTests
    {
        [Fact]
        public void Test1()
        {
            var container = new WindsorContainer().Install(new Installer());

            var integrationTestMockBuilder = new IntegrationTestMockBuilder<ITestIntegrationApp, TestIntegrationApp>(container,
                typeof(IExternalSupplierClass));

            var mockDataFromSupplier = "Mock data from supplier";

            integrationTestMockBuilder.GetRelatedMock<IExternalSupplierClass>()
                .Setup(x => x.GetDataFromUnreliableSupplier()).Returns(() => mockDataFromSupplier);

            var expectedResult = mockDataFromSupplier + "Data from DB" + "Other data from DB";

            var result = integrationTestMockBuilder.GetTestedService().DoStuffWithServices();
            result.Should().Be(expectedResult);
        }
    }
}

```

WOW!!! AMAZING :P

But seriously, this is a really nice addition, and for me it made integration tests so much easier to write (with removing changing/unreliable factors) ... I recommend it whole heartedly! ^_^

