Welcome to the Appium_Selenium_Samples wiki!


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

