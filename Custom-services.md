## Custom services setup:

    using System;
    using IntegrationTests.BrowserTests;
    using OpenQA.Selenium;
    using OpenQA.Selenium.Chrome;
    using WebDriverManager;
    using WebDriverManager.DriverConfigs.Impl;
    using WebDriverManager.Services.Impl;
    using Xunit;
    
    namespace IntegrationTests.DriverManagerTests
    {
        public sealed class CustomServiceTests : IDisposable
        {
            private IWebDriver _webDriver;
            private readonly BinaryService _customBinaryService;
            private readonly VariableService _customVariableService;
    
            public CustomServiceTests()
            {
                _customBinaryService = new BinaryService();
                _customVariableService = new VariableService();
            }
    
            [Fact, Trait("Category", "Browser")]
            public void CustomServiceTest()
            {
                new DriverManager(_customBinaryService, _customVariableService).SetUpDriver(new FirefoxConfig());
                _webDriver = new ChromeDriver();
                _webDriver.Navigate().GoToUrl("https://www.wikipedia.org");
                Assert.Equal("Wikipedia", _webDriver.Title);
            }
    
            public void Dispose()
            {
                _webDriver.Close();
                _webDriver.Quit();
            }
        }
    }