**Why PCL and not Shared Project?**

With C# Views it is possible to write the MvvM either as a PCL or as a shared project. It is not possible to do that with XAML, you must use a PCL. You might think that this would be a disadvantage because in C# shared projects you can use "#ifdef" statements to conditionally compile code dependent on target platform. Thus you might reason that this would make maintaining and understanding the coding more productive.

However Xamarin XAML achieves a similar outcome using a class known as the Device. This class although part of the Portable Class Library has methods that return different values depending on the native platform your App is installed on. Here are some examples:

  the OnPlatform element to vary attributes between platforms. Plus there is an extension in the XAML schema that allows you to conditionally vary the layout dependent on screen size.

In our view then, the MvvM should always be coded in a PCL. In a later example though we will demonstrate how a solution based on PCL can also make use of a shared project to native platform interfacing. See [Platform Tweaks](http://developer.xamarin.com/guides/cross-platform/xamarin-forms/working-with/platform-specifics/)

Examples:

- **Device.OS** returns an enum so you know what Operating system you are on. enum TargetPlatform {Other, iOS, Android, WinPhone, Windows}

- **Device.OnPlatform** this allows you to choose an appropriate value dependent on platform. This function can be used directly in XAML coding whereas most cannot.

- **Device.Idiom** another enum that will tell you if you are on a Tablet or a Phone.

- **Device.GetNamedSize** used for getting fonts using device relative sizing.

With the exception of OnPlatform these static functions cannot be used directly in XAML. However you can write a small static class and then use them in XAML Resource dictionaries. We should demonstrate this latter.