There are two core classes that you need to write in your App to gain access to the MvvmCross-Forms framework. They cannot be provided via a NuGet package, however if you start your App by cloning one of the Samples, these classes will already exist, but you may need to modify them.

![Shows how App components relate](https://github.com/PeterBurke/MvvmCross-Forms/blob/master/WikiImages/HowAppRelates.png)

In the above diagram we see the anatomy of an MvvmCross-Forms App. The two core classes have been shaded.

Starting from the bottom left we have the "NATIVE APPLICATION". This coding varies dependent on which native operating system it sits. In our examples this coding was contributed originally via the Xamarin Visual Studio Template.

The Setup class is actually a subclass of one of the Mvx???Setup classes provided via linking to our NuGet package. There is one of these classes for each target platform, e.g. MvxTouchSetup, MvxDroidSetup, ...

The up arrow indicates that the native application will make calls to the Portable Class Library and remain in there for the life of the Application.

The shaded App class lives in the PCL and contains a constructor and an Initialize method. We will return to those shaded classes below.

When the PCL MvvM needs to do something external like drawing on the screen, it does so by calling into additional PCL's provided by Xamarin, MvvmCross and other providers such as SQLite. When one of these needs to do something at the operating system level it must make a call into a native library again provided by Xamarin, MvvmCross, ..., as shown in the lower right.

These additional native libraries cannot be linked at compile time as that would create a circular reference. The way out of this is to make these reverse path assemblies expose an interface and then link to the interface at compile time. The actual linkage in then made concrete via an Inversion of Control container, of which MvvmCross provides. These native assemblies can then given permissions access the services provided by the native platform.


