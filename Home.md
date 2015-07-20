**Welcome to the MvvmCross-Forms wiki!**

MvvmCross-Forms is a derivative of MvvmCross that targets Xamarin Forms cross platform development. The objective is to make it easy for developers to get started with the combination of Xamarin Forms and MvvmCross framework and plugins.

**Recap Xamarin Forms**

Originally Xamarin cross platform development had three target platforms: 
- iOS, 
- Android,
- Windows Phone (Silverlight). 

A solution contained four projects: 
- A portable class library (PCL),
- iOS target, 
- Android target,
- Windows Phone target.

With reference to the Model View Controller pattern, the PCL contained "Model" and "Controller" coding that was common to all platforms and accounted for about 80% of the coding for each platform. This still left 20% of the coding on each platform that was related to the "View" and also to platform specific adaptations.

When it came to coding the View on each platform, each had its own set of visual elements and own design tools like Xcode for iOS. So all told, in order to build for all three platforms, we had to repeat 20% three times so in fact coding of the PCL represented about 57% and coding the View 43%. So many shops preferred alternatives to Xamarin such as Apache Cordova. 

Xamarin Forms was introduced in Xamarin 3 on May 28, 2014. It is based on the Model View ViewModel pattern, where the each View has a two way binding to a ViewModel. When you update the View on screen, the ViewModel is automatically updated and vice versa. Xamarin Forms came with its own set of visual elements (mostly mapped to the equivalent in the native platform) so it became possible to write the View just once and have it work on all targets. With this innovation the amount of platform specific coding reduced from 20% to about 5%.

**Xamarin Forms and MvvMCross a Good Fit**

Xamarin Forms and MvvMCross are a very good fit because they are both based on the MvvM pattern. Also because MvvMCross has a system of plugins, the requirement for 5% platform coding can be reduced further. Many common situations where you need to create platform specific code have already been solved via MvvMCross plugins. Examples:
- **WebBrowser:** access information off the Web available in HTML pages,
- **Text Messaging:** send a Text Message to a phone number
- **SQLite:** SQLite stores its data in a file but each native file system is different, additionally some targets already include SQLite as part of the operating system and some do not. The MvvMCross SQLite Plugin takes care of these interfacing issues so that you only need to be concerned about how you use SQLite in you PCL.

**New Platform Targets introduced**

On Apr 29, 2015 Microsoft released Visual Studio 2015 RC and this included Xamarin Cross Platform development introducing two new platform targets: Windows 8.1 (sometimes referred to as WinRT or WinRT Tablet) and Windows Phone 8.1 (the original windows phone target is based on Silverlight and is still available, this target does not use Silverlight).

**New Platform Target coming**

Xamarin are working on a Universal Windows Application (UWA) target for Windows 10. Apps written for Windows 10 will run on all Windows devices including Desktop, Tablet and Phone.

**About MvvmCross-Forms**

MvvmCross by itself is lacking functionality to work with Xamarin Forms. MvvmCross-Forms provides a set of "Form Presenters", these are assemblies one for the PCL and one for each platform target. These provide the interfacing between Xamarin Forms and MvvMCross plus Plugins.

**The MvvmCross-Forms Samples**

The easiest way to get started with MvvmCross-Forms is to pick one of the sample solutions, copy it and modify the coding to provide the desired application.

When Xamarin Forms first came out there were two options for writing your Views (called pages in MvvmCross-Forms):
- as C#
- as XAML

C# was chosen by many because they had no experience with XAML and because they could use intellisense to improve the speed of learning and code writing. However XAML is a superior option for many reasons:
- XAML is a reduction in code writing
- Xamarin XAML includes a very simple way to vary the presentation between platforms within the XAML
- With Universal Windows Applications the aim is to adjust the presentation according to screen size. This can be achieved very simply in XAML.

MvvmCross-Forms supports both c# Pages and XAML pages. In fact the only thing you need to be aware of is that in XAML samples on the Xamarin web site, the binding of the ViewModel to the view occurs in XAML. The assumption is that the View is created first and then XAML scripts the loading of the ViewModel.

This will not work when using MvvmCross because MvvmCross creates the View and the ViewModel independently then binds them. Also MvvmCross typically works with a convention that the App navigates to a ViewModel not a View, and the View is located via a naming convention. Recently [stefandevo](https://github.com/stefandevo) added functionality to allow for loading a different View depending on the Device.

So if you have some XAML that you want to use, remove the binding from the XAML and then it will work with MvvmCross-Forms exactly like a c# View.