### Issue 1 : Failed to create WDA session. Retrying
**Solution 1:**

Update the Driver 


**Solution 2:**
- Try with the latest .iPA or .APP file

**Solution 3:**

Step 1: In Xcode: Preferences -> Derived Data. Then remove all folder inside that folder. 

Step 2: Clean Xcode (Command + Shift + K), then Quit Xcode. 

Step 3: Re-open workspace and Build app to simulator. 

Step 4: Quit all Xcode and Simulator, run Appium and edit again key app of Capabilities, and place it correct with your new new yourApp.app path.

### Issue 2 : Can't launch my own app with Appium
**Solution :**


Add these capabilities : 

Trying to run my app on an iPhone 5 Simulator:
exports.ios91 = 

{

  browserName: '',

  'appium-version': '1.3',

  platformName: 'iOS',

  platformVersion: '9.1',

  deviceName: 'iPhone 5',

  app: undefined // will be set later

};

Refer this : https://github.com/appium/appium/issues/6377

### Issue 3 : App crashing multiple times on launching the Appium server

Reference link for solution :
1. github.com/appium/appium-desktop/issues/308
2. github.com/appium/appium-desktop/issues/536

_NOTE_ : 

Added this line to capabilities but still did not work :
"forceMjsonwp = true"

// This forces it to use an MJSONWP session so that it will be compatible with Appium Desktop.

### Best Practice :
Prefer adding maven dependencies over JAR files to the Project as they can be easily committed to the Git and fetched to another machine later on.