# Appium Mobile Test Framework

![Java](https://img.shields.io/badge/Java-11+-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-2.x-662D91?style=flat-square)
![TestNG](https://img.shields.io/badge/TestNG-7.x-FF6C37?style=flat-square)
![iOS](https://img.shields.io/badge/iOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-9%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![BrowserStack](https://img.shields.io/badge/BrowserStack-Device_Farm-FF6C37?style=flat-square)

Unified **iOS + Android** mobile automation framework using **Appium 2.x + TestNG**. Features an **18-locale regression suite** in a single codebase. Established iOS and Android testing capability from scratch, adopted as team standard at Publicis Sapient across multiple e-commerce clients.

---

## Key Highlights

- **18-locale coverage** in one unified Java codebase
- - **iOS + Android** from a single test class using platform-conditional logic
  - - **BrowserStack** device farm integration for real device testing
    - - **Page Object Model** with platform-specific page variants
      - - **Appium 2.x** with UIA2 (Android) and XCUITest (iOS) drivers
        - - **Parallel execution** on multiple devices simultaneously
          - - **Gesture support**: swipe, scroll, tap, long press, pinch/zoom
           
            - ---

            ## Architecture

            ```
            appium-mobile-test-framework/
            ├── src/
            │   ├── main/java/
            │   │   ├── base/
            │   │   │   ├── BaseTest.java              # AppiumDriver lifecycle
            │   │   │   └── BasePage.java              # Common mobile actions
            │   │   ├── drivers/
            │   │   │   ├── DriverFactory.java         # iOS/Android driver factory
            │   │   │   ├── IOSCapabilities.java       # XCUITest capabilities
            │   │   │   └── AndroidCapabilities.java   # UIA2 capabilities
            │   │   ├── pages/
            │   │   │   ├── android/
            │   │   │   │   ├── HomePageAndroid.java
            │   │   │   │   ├── ProductPageAndroid.java
            │   │   │   │   └── CartPageAndroid.java
            │   │   │   └── ios/
            │   │   │       ├── HomePageIOS.java
            │   │   │       ├── ProductPageIOS.java
            │   │   │       └── CartPageIOS.java
            │   │   └── utils/
            │   │       ├── GestureUtils.java          # Swipe, scroll, tap gestures
            │   │       ├── LocaleManager.java         # 18-locale configuration
            │   │       └── AppManager.java            # App install/reset utility
            │   └── test/java/
            │       ├── smoke/
            │       │   └── MobileSmokeTest.java
            │       └── regression/
            │           ├── HomePageTest.java
            │           ├── ProductBrowseTest.java
            │           ├── CartTest.java
            │           └── LocaleRegression.java      # 18-locale test suite
            ├── capabilities/
            │   ├── ios_local.json
            │   ├── android_local.json
            │   └── browserstack.json
            ├── apps/
            │   └── README.md                          # App binary placement guide
            ├── testng/
            │   ├── testng-ios.xml
            │   ├── testng-android.xml
            │   └── testng-parallel-devices.xml
            └── pom.xml
            ```

            ---

            ## Quick Start

            ```bash
            # Start Appium server
            appium --port 4723

            # Run Android smoke tests (local)
            mvn test -Dsuite=testng/testng-android.xml -Dplatform=android -Ddevice=local

            # Run iOS regression (local)
            mvn test -Dsuite=testng/testng-ios.xml -Dplatform=ios -Ddevice=local

            # Run on BrowserStack device farm
            mvn test -Dsuite=testng/testng-parallel-devices.xml -Dplatform=browserstack
            ```

            ---

            ## Core Components

            ### DriverFactory.java

            ```java
            package drivers;

            import io.appium.java_client.AppiumDriver;
            import io.appium.java_client.android.AndroidDriver;
            import io.appium.java_client.ios.IOSDriver;
            import org.openqa.selenium.remote.DesiredCapabilities;
            import utils.ConfigManager;
            import java.net.URL;

            public class DriverFactory {

                private static final ThreadLocal<AppiumDriver> driver = new ThreadLocal<>();

                public static AppiumDriver createDriver(String platform, String device) throws Exception {
                    AppiumDriver appiumDriver;
                    URL appiumUrl = new URL(ConfigManager.getAppiumServer());

                    switch (platform.toLowerCase()) {
                        case "android":
                            appiumDriver = new AndroidDriver(appiumUrl, AndroidCapabilities.get(device));
                            break;
                        case "ios":
                            appiumDriver = new IOSDriver(appiumUrl, IOSCapabilities.get(device));
                            break;
                        case "browserstack":
                            DesiredCapabilities caps = BrowserStackCapabilities.get(platform, device);
                            appiumDriver = new AppiumDriver(new URL(ConfigManager.getBSUrl()), caps);
                            break;
                        default:
                            throw new IllegalArgumentException("Unsupported platform: " + platform);
                    }
                    driver.set(appiumDriver);
                    return appiumDriver;
                }

                public static AppiumDriver getDriver() { return driver.get(); }

                public static void quitDriver() {
                    if (driver.get() != null) {
                        driver.get().quit();
                        driver.remove();
                    }
                }
            }
            ```

            ### BasePage.java (Mobile)

            ```java
            package base;

            import io.appium.java_client.AppiumDriver;
            import io.appium.java_client.MobileElement;
            import io.appium.java_client.TouchAction;
            import io.appium.java_client.touch.WaitOptions;
            import io.appium.java_client.touch.offset.PointOption;
            import org.openqa.selenium.By;
            import org.openqa.selenium.Dimension;
            import org.openqa.selenium.support.ui.ExpectedConditions;
            import org.openqa.selenium.support.ui.WebDriverWait;
            import java.time.Duration;

            public class BasePage {

                protected AppiumDriver driver;
                protected WebDriverWait wait;

                public BasePage(AppiumDriver driver) {
                    this.driver = driver;
                    this.wait = new WebDriverWait(driver, Duration.ofSeconds(20));
                }

                protected MobileElement waitAndFind(By locator) {
                    return (MobileElement) wait.until(ExpectedConditions.visibilityOfElementLocated(locator));
                }

                protected void tap(By locator) {
                    waitAndFind(locator).click();
                }

                protected void typeText(By locator, String text) {
                    MobileElement element = waitAndFind(locator);
                    element.clear();
                    element.sendKeys(text);
                }

                protected void swipeUp() {
                    Dimension size = driver.manage().window().getSize();
                    int startY = (int) (size.height * 0.8);
                    int endY = (int) (size.height * 0.2);
                    int centerX = size.width / 2;
                    new TouchAction(driver)
                        .press(PointOption.point(centerX, startY))
                        .waitAction(WaitOptions.waitOptions(Duration.ofMillis(500)))
                        .moveTo(PointOption.point(centerX, endY))
                        .release()
                        .perform();
                }

                protected void swipeToElement(By locator, int maxSwipes) {
                    for (int i = 0; i < maxSwipes; i++) {
                        try {
                            if (driver.findElement(locator).isDisplayed()) return;
                        } catch (Exception e) {
                            swipeUp();
                        }
                    }
                }

                protected boolean isElementPresent(By locator) {
                    try {
                        return waitAndFind(locator).isDisplayed();
                    } catch (Exception e) {
                        return false;
                    }
                }
            }
            ```

            ### LocaleRegression.java (18-locale test suite)

            ```java
            package regression;

            import base.BaseTest;
            import org.testng.Assert;
            import org.testng.annotations.DataProvider;
            import org.testng.annotations.Test;
            import pages.android.HomePageAndroid;
            import pages.ios.HomePageIOS;

            public class LocaleRegression extends BaseTest {

                @DataProvider(name = "localeData")
                public Object[][] getLocaleData() {
                    return new Object[][] {
                        // locale, language, expectedCurrency, platform
                        {"en_US", "English",  "USD", "android"},
                        {"en_GB", "English",  "GBP", "ios"},
                        {"fr_FR", "French",   "EUR", "android"},
                        {"de_DE", "German",   "EUR", "ios"},
                        {"es_ES", "Spanish",  "EUR", "android"},
                        {"it_IT", "Italian",  "EUR", "ios"},
                        {"ja_JP", "Japanese", "JPY", "android"},
                        {"ko_KR", "Korean",   "KRW", "ios"},
                        {"zh_CN", "Chinese",  "CNY", "android"},
                        {"pt_BR", "Portuguese","BRL","ios"},
                        {"nl_NL", "Dutch",    "EUR", "android"},
                        {"sv_SE", "Swedish",  "SEK", "ios"},
                        {"da_DK", "Danish",   "DKK", "android"},
                        {"nb_NO", "Norwegian","NOK", "ios"},
                        {"fi_FI", "Finnish",  "EUR", "android"},
                        {"pl_PL", "Polish",   "PLN", "ios"},
                        {"ru_RU", "Russian",  "RUB", "android"},
                        {"ar_SA", "Arabic",   "SAR", "ios"}
                    };
                }

                @Test(dataProvider = "localeData",
                      description = "Verify homepage renders correctly for each locale")
                public void testHomePageLocale(String locale, String language,
                                               String currency, String platform) {
                    // Set device locale
                    getDriver().executeScript("mobile: setLocale", locale);

                    if (platform.equals("android")) {
                        HomePageAndroid homePage = new HomePageAndroid(getDriver());
                        Assert.assertTrue(homePage.isLoaded(), "Home page should load for locale: " + locale);
                        Assert.assertEquals(homePage.getCurrencySymbol(), currency,
                            "Currency mismatch for locale: " + locale);
                    } else {
                        HomePageIOS homePage = new HomePageIOS(getDriver());
                        Assert.assertTrue(homePage.isLoaded(), "Home page should load for locale: " + locale);
                        Assert.assertEquals(homePage.getCurrencySymbol(), currency);
                    }
                }
            }
            ```

            ---

            ## BrowserStack Integration

            ```json
            // capabilities/browserstack.json
            {
              "devices": [
                {
                  "deviceName": "Samsung Galaxy S22",
                  "platformName": "Android",
                  "platformVersion": "12.0",
                  "app": "bs://your-app-hash"
                },
                {
                  "deviceName": "iPhone 14",
                  "platformName": "iOS",
                  "platformVersion": "16.0",
                  "app": "bs://your-app-hash"
                },
                {
                  "deviceName": "Google Pixel 6",
                  "platformName": "Android",
                  "platformVersion": "12.0",
                  "app": "bs://your-app-hash"
                }
              ]
            }
            ```

            ---

            ## Test Coverage

            | Test Suite | Android | iOS | Locales |
            |-----------|---------|-----|---------|
            | Smoke | 8 | 8 | - |
            | Product Browsing | 12 | 12 | - |
            | Cart & Checkout | 10 | 10 | - |
            | Locale Regression | 9 | 9 | 18 |
            | Gesture Tests | 6 | 6 | - |
            | **Total** | **45** | **45** | **18** |

            ---

            ## Author

            **Anuj Gupta** — Senior QA Automation Engineer / Staff SDET
            [LinkedIn](https://linkedin.com/in/anuj-gupta-sdet) | anuj180993@gmail.com
