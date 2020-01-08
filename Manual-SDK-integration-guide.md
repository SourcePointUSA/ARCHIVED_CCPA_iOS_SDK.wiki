## Swift
1. Clone [CCPAConsentViewController](https://github.com/SourcePointUSA/CCPA_iOS_SDK/)'s repo.
2. Copy the `CCPAConsentViewController` folder from the `CCPAConsentViewController` repo to your project. Make sure to select `Added folders: Create Groups` like shown in the picture below.

![Select Added Folders: Create Groups](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/CopyingConsentViewControllerFolder.png)
3. You may now use `CCPAConsentViewController`

## Objective-C
1. Clone [CCPAConsentViewController](https://github.com/SourcePointUSA/CCPA_iOS_SDK/)'s repo.
2. Copy the `CCPAConsentViewController` folder from the `CCPAConsentViewController` repo to your project. Make sure to select `Added folders: Create Groups` like shown in the picture below.

![Select Added Folders: Create Groups](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/CopyingConsentViewControllerFolder.png)
3. If you don't have one yet, XCode will prompt you about creating a bridging header. Click on `Create Bridging Header`.

![Select Create Bridging Header](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/BridgingHeader.png)
4. Finally, on your `ViewController.m` file, `#import "YourProjectsProductName-Swift.h"`
7. You may now use `CCPAConsentViewController`

## Troubleshooting

1. If your project is a framework itself, you'll need to `#import "YourProductsName/YourProductsName-Swift.h"` (instead of `#import "YourProductsName-Swift.h"`).
2. If you're not able to import the header mentioned above, make sure your Target's Product Name is defined. Try setting it to the name of your Project.

![Target Settings](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/TargetSettings.png)
3. Some people had to set the option `Define Modules > YES` as well. 
4. If your project's name have spaces in it, substitute them by underscores when importing the header file like `#import "My_Project-Swift.h"`
