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

    public interface ILibraryClass
    {
        string GetInfoFromExternalSupplierAndDb();
    }

    public class LibraryClass : ILibraryClass
    {
        private readonly IExternalSupplierClass _externalSupplier;
        private readonly ILoggerClass _logger;

        public LibraryClass(IExternalSupplierClass externalSupplier, ILoggerClass logger)
        {
            _externalSupplier = externalSupplier;
            _logger = logger;
        }

        public string GetInfoFromExternalSupplierAndDb()
        {
            return $"Data from supplier: {_externalSupplier.GetDataFromUnreliableSupplier()}";
        }

        public string MethodWeAreNotTestingRightNow()
        {
            return $"Logger message: {_logger.LogMessage()}";
        }
    }
```
```csharp
       [Fact]
        public void OldWayTest()
        {
            var mockDataFromSupplier = "Mocked data from test supplier";
            var expectedResult = $"Data from supplier: {mockDataFromSupplier}";

            var loggerMock = new Mock<ILoggerClass>();
            var externalSupplierClassMock = new Mock<IExternalSupplierClass>();
            externalSupplierClassMock.Setup(x => x.GetDataFromUnreliableSupplier())
                .Returns(() => mockDataFromSupplier);

            var testedService = new LibraryClass(externalSupplierClassMock.Object, loggerMock.Object);

            var result = testedService.GetInfoFromExternalSupplierAndDb();
            result.Should().Be(expectedResult);
        }

        [Fact]
        public void WithEasyMoqTest()
        {
            var mockBuilder = new MockBuilder<ILibraryClass, LibraryClass>();

            var mockDataFromSupplier = "Mocked data from test supplier";
            var expectedResult = $"Data from supplier: {mockDataFromSupplier}";

            mockBuilder.GetRelatedMock<IExternalSupplierClass>()
                .Setup(x => x.GetDataFromUnreliableSupplier()).Returns(() => mockDataFromSupplier);

            var result = mockBuilder.GetTestedService().GetInfoFromExternalSupplierAndDb();
            result.Should().Be(expectedResult);
        }
    }
            var result = testedService.GetInfoFromExternalSupplierAndDb();
            result.Should().Be(expectedResult);
        }

        [Fact]
        public void WithEasyMoqTest()
        {
            var mockBuilder = new MockBuilder<ILibraryClass, LibraryClass>();

            var mockDataFromSupplier = "Mocked data from test supplier";
            var expectedResult = $"Data from supplier: {mockDataFromSupplier}";

            mockBuilder.GetRelatedMock<IExternalSupplierClass>()
                .Setup(x => x.GetDataFromUnreliableSupplier()).Returns(() => mockDataFromSupplier);

            var result = mockBuilder.GetTestedService().GetInfoFromExternalSupplierAndDb();
            result.Should().Be(expectedResult);
        }
```
```csharp
    public class LibraryClassWithBaseTests : BaseServiceTest<ILibraryClass, LibraryClass>
    {
        [Fact]
        public void WithEasyMoqTest()
        {
            var mockDataFromSupplier = "Mocked data from test supplier";
            var expectedResult = $"Data from supplier: {mockDataFromSupplier}";

            GetRelatedMock<IExternalSupplierClass>()
                .Setup(x => x.GetDataFromUnreliableSupplier()).Returns(() => mockDataFromSupplier);

            var result = GetTestedService().GetInfoFromExternalSupplierAndDb();
            result.Should().Be(expectedResult);
        }
    }
```
* **Notice again the improvement in readability!**
* **Notice again the reduction in the number of lines. We went down from 9 lines to 6/7 lines, and this is just with 2 dependencies... I've had cases where it was over a 30!**