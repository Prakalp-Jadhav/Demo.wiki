### # Issue 1 : Failed to create WDA session. Retrying
**Solution 1:**

Update the Driver 


**Solution 2:**
- Try with the latest .iPA or .APP file


**Solution 3:**
- Alway try with the latest build


**Solution 4:**

Step 1: In Xcode: Preferences -> Derived Data. Then remove all folder inside that folder. 

Step 2: Clean Xcode (Command + Shift + K), then Quit Xcode. 

Step 3: Re-open workspace and Build app to simulator. 

Step 4: Quit all Xcode and Simulator, run Appium and edit again key app of Capabilities, and place it correct with your new new yourApp.app path.