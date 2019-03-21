Welcome to the Appium_Selenium_Samples wiki!

**POM.xml**:

`<?xml version="1.0" encoding="UTF-8"?>`
`<project xmlns="http://maven.apache.org/POM/4.0.0"`
         `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
         `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`
    `<modelVersion>4.0.0</modelVersion>`

    `<groupId>CalculatorTest</groupId>`
    `<artifactId>CalculatorTest</artifactId>`
    `<version>1.0-SNAPSHOT</version>`

    `<dependencies>`
            `<!-- https://mvnrepository.com/artifact/io.appium/java-client -->`
            `<dependency>`
                `<groupId>io.appium</groupId>`
                `<artifactId>java-client</artifactId>`
                `<version>7.0.0</version>`
            `</dependency>`

            `<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->`
            `<dependency>`
                `<groupId>org.seleniumhq.selenium</groupId>`
                `<artifactId>selenium-java</artifactId>`
                `<version>3.141.59</version>`
            `</dependency>`

            `<!-- https://mvnrepository.com/artifact/org.testng/testng -->`
            `<dependency>`
                `<groupId>org.testng</groupId>`
                `<artifactId>testng</artifactId>`
                `<version>6.14.3</version>`
                `<scope>test</scope>`
            `</dependency>`
    `</dependencies>`

`</project>`

**Instructions for automating webview app**:

Prerequisites:
apk with setWebContentsDebuggingEnabled flag set to true,
desktop chrome browser to inspect elements
`Inspecting WEBVIEW elements of application:`

`Refer link:https://developer.chrome.com/devtools/docs/remote-debugging#configure-webview`

`Appium comes with built-in hybrid support via Chromedriver. Appium also uses Selendroid under the hood for webview support on devices older than 4.4. (In that case, you’ll want to specify "automationName": "selendroid" as a desired capability).`

`Make sure setWebContentsDebuggingEnabled is set to true.`



`        DesiredCapabilities cap = new DesiredCapabilities();`
        `cap.setCapability("deviceName","emulator-5554");//"3300555e39a14231");`
        `cap.setCapability("appPackage","com.bitquality.object");`
        `cap.setCapability("app",`
                `"/Users/user123/Downloads/android-debug(1).apk");`

        `cap.setCapability("fullReset", false);`
        `cap.setCapability("autoAcceptAlerts", true);`
        `cap.setCapability("newCommandTimeout", 20);`
        `AndroidDriver driver=null;`
        `try {`
            `driver = new AndroidDriver(new URL("http://0.0.0.0:4724/wd/hub"),cap);`
        `} catch (MalformedURLException e) {`
            `e.printStackTrace();`
        `}`

        `System.out.println(".....................");`
        `System.out.println(driver.getConnection());`
        `System.out.println(".....................");`

        `// Switching to webview`
        `Set<String> contextNames = driver.getContextHandles();`
        `for (String contextName : contextNames) {`
            `System.out.println(contextNames); //prints out something like [NATIVE_APP, WEBVIEW_<APP_PKG_NAME>]`
        `}`
        `// [NATIVE_APP, WEBVIEW_chrome, WEBVIEW_com.capco.apricot]`
        `driver.context("WEBVIEW_com.bitquality.automator"); // set context to WEBVIEW_<APP_PKG_NAME>`

        `System.out.println(driver.getPageSource());`
`//	do web testing`
        `String myText = driver.findElement(By.cssSelector(".green_button")).getText();`




Java code for automating hybrid apps:

`// Switching to webview`

`Set<String> contextNames = driver.getContextHandles();`

`for (String contextName : contextNames) {`

	`System.out.println(contextNames); //prints out something like [NATIVE_APP, WEBVIEW_<APP_PKG_NAME>]`

`}`

`driver.context(contextNames.toArray()[1]); // set context to WEBVIEW_<APP_PKG_NAME>`

`//	do web testing`

`String myText = driver.findElement(By.cssSelector(".green_button")).click();`

`//	Switching back to NATIVE_APP`

`driver.context("NATIVE_APP");`

`// 	do more native testing if we want`

 `driver.findElement(By.name("home")).click();`

