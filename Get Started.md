1. Download Project SDK source code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK.git
```

2. Download Face++ LicMgr SDK
---

Please create an account on [Face++ website](https://www.faceplusplus.com/), and download iOS SDK from the console.

![Download LicMgr SDK](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_001.png)

3. Import Static Library
---

* Open `MegviiLicMgr-iOS-SDK/MGLicMgrSDK.xcodeproj` project file;
* Unzip the SDK downloaded from Face++ website, copy `libMegviiLicenseManager-0.2.0.a` (we use SDK version 0.2.0 here as an example) to `MegviiLicMgr-iOS-SDK/MGLicMgrSDK/licenseSDK/`;
* Set project files, in `MGLicMgrSDK > Build Setting`, search for `Current Project Version`, change it as the SDK version (such as 0.2.0);
* Choose `scheme > MGLicMgrSDK`, click run, the static link library will then be compiled;

4. Export Static Library
---

You have compiled SDK, now you can export SDK in order to integrate it into your projects.

* libMGLicMgrSDK-0.2.0.a has been generated, which is the compiled Objective-C SDK;
* Navigate to the enclosing folder of libMGLicMgrSDK-0.2.0.a. All the files in this folder (including the header file, model) are the static library we exported.

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_009.png)

5. Next Step
---

* After compiling a static library, you need to [integrate this SDK into your project](https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK/wiki/%E9%9B%86%E6%88%90%E5%88%B0%E4%BD%A0%E7%9A%84%E9%A1%B9%E7%9B%AE%E4%B8%AD); 
* You can learn more about how to use [LicMgr iOS API](https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK/wiki/%E6%8E%88%E6%9D%83%E7%AE%A1%E7%90%86-iOS-API).