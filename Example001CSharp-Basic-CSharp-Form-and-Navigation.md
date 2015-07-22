This example demonstrates creating the core of an App in a portable class library and then getting it working on the target platforms. We need to demonstrate binding a page to a ViewModel by echoing data typed into one element back to another element.

We also need to demonstrate clicking a button that fires a Command that will navigate from one page to another.

**Why PCL and not Shared Project?**

With C# Views it is possible to write the MvvM either as a PCL or as a shared project. It is not possible to do that with XAML, you must use a PCL. You might think that this would be a disadvantage in C# you can use "#ifdef" statements to conditionally compile code dependent on target platform. However Xamarin XAML achieves a similar outcome using the OnPlatform element to vary attributes between platforms. Plus there is an extension in the XAML schema that allows you to conditionally vary the layout dependent on screen size.

In our view then, the MvvM should always be coded in a PCL. In a later example though we will demonstrate how a solution based on PCL can also make use of a shared project to native platform interfacing.