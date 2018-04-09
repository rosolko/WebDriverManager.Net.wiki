## Custom config class:

    using WebDriverManager.DriverConfigs.Impl;
    
    namespace IntegrationTests.DriverManagerTests
    {
        public class TaobaoChromeConfig : ChromeConfig
        {
            public override string GetName()
            {
                return "TaobaoChrome";
            }
    
            public override string GetUrl32()
            {
                return "https://npm.taobao.org/mirrors/chromedriver/<version>/chromedriver_win32.zip";
            }
        }
    }



## Custom config usage:

    using System;
    using IntegrationTests.BrowserTests;
    using OpenQA.Selenium;
    using OpenQA.Selenium.Chrome;
    using WebDriverManager;
    using Xunit;
    
    namespace IntegrationTests.DriverManagerTests
    {
        public sealed class CustomConfigTests : IDisposable
        {
            private IWebDriver _webDriver;
    
            [Fact]
            public void CustomConfigTest()
            {
                new DriverManager().SetUpDriver(new TaobaoChromeConfig());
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