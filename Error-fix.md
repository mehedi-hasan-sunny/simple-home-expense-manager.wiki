* If ionic icons are not showing in the app then go to cordova project and run <br>
 `cordova plugin add cordova-plugin-ionic-webview@latest`

* After opening the app if this error message pops up
  ```
   Application Error Connection to server was unsuccessful 
   (file:///android_asset/www/main.html)
  ```
  Solution: <br/>
  Open `config.xml` file from cordova project and add
   ```
   <preference name="loadUrlTimeoutValue" value="60000" />
   //To make the app load faster add these lines 
   <preference name="AutoHideSplashScreen" value="false" />
   <preference name="SplashScreenDelay" value="none" />
  ```