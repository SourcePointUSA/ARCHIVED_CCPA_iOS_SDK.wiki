1. Create a Cartfile in the same directory where your .xcodeproj or .xcworkspace is, Run the following command to create the Cartfile:

         touch Cartfile
2. Open the Cartfile in Xcode, Run the following command to open the Cartfile:

         open -a Xcode Cartfile
3. Add the following two frameworks into Cartfile :

         github "https://github.com/SourcePointUSA/CCPA_iOS_SDK.git" == 1.0.1
4. Close your Cartfile in Xcode and head back to Terminal. Run the following command:

    	 carthage update --platform iOS
5. ### Adding Frameworks to Your Project:
   Back in Xcode, go to Project Navigator. Select the target, choose the General tab at the top, and scroll down to Linked 
   Frameworks and Libraries section at the bottom.
   In the Carthage Finder window, navigate into Carthage/Build/iOS. Drag **CCPAConsentViewController.framework** into the Linked Frameworks and Libraries section in Xcode.

6. On your application targets’ Build Phases settings tab, click the + icon and choose New Run Script Phase. Create a Run Script in which you specify your shell (ex: /bin/sh), add the following contents to the script area below the shell:
   
      ```/usr/local/bin/carthage copy-frameworks```
     
Also enable both the flag below script i.e. **Show environment variables in build log** flag and **Run script only when installing** flag
7. Add the paths to the frameworks under “Input Files": 

        $(SRCROOT)/Carthage/Build/iOS/CCPAConsentViewController.framework

8. Add the paths to the copied frameworks to the “Output Files”: 
	 
       $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/CCPAConsentViewController.framework 
