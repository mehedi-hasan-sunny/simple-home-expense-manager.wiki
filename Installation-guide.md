
1. Install node.js in your system

2. Install vue-cli run <br>
`npm install -g @vue/cli @vue/cli-init` 

3. Create vue prject <br>
`vue init webpack simple-home-expense-manager`

4. Go to project directory and run <br>
 `npm install` <br/>
 `npm i @ionic/vue @ionic/core`

5. Open `main.js` from project folder and add these lines <br>
    ```
    import { Ionic } from '@ionic/vue';
    Vue.use(Ionic);`
    require('@ionic/core/css/ionic.bundle.css');
   ```

6. Build your vue project <br/>
   `npm run build`

7. Install cordova globally <br/>
   `npm install -g cordova`

8. Go to your desired directory and create a cordova project <br/>
   `cordova create ionic-vue-cordova`

9. Go to cordova project directory and run <br/>
    ```
    cordova platform add ios --save
    cordova platform add android --save
    ```

10. Open `www` folder from cordova project and delete all files. <br/>
    Now go to your ionic vue project and copy all the build files from `dist` folder.<br>
    Paste copied files to your cordova project's `www` folder.
    <br/>
    OR
    <br/>
    Simply open `config/index.js` from vue project then change the target build folder to `www`:
      ```   
       build: {
       // Template for index.html
       index: path.resolve(__dirname, '../../ionic-vue-cordova/www/index.html'),
       // Paths
       assetsRoot: path.resolve(__dirname, '../../ionic-vue-cordova/www'),
       assetsSubDirectory: 'static',
       assetsPublicPath: './',  
     ```
     Then run `npm run build` <br/> 
11.  Add the line to the `index.html` file:

      ```
        <script type="text/javascript" src="cordova.js"></script>
      ```
    
12. Now connect your phone and run
     ```
     cordova run ios --device
     cordova run android --device
     ```
