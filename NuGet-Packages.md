[NuGet Packages](https://www.nuget.org/packages?q=CocosSharp) are available for Mac and Windows.

The NuGet packages that we offer give you either a complete cross-platform PCL-based approach, or give you low-level access to the various features on individual platforms.

So you need to choose if you want to use low-level features with Shared Projects, or if you want your code to be 100% portable in the form of using a Portable Class Library.

# Platform Specific Libraries

If you are using Shared Projects for sharing code, or you need to access low level features, you get a wider range of options, and you should include the NuGet for a specific platform on your containing package.

These are the options available:

[CocosSharp for Mac](https://www.nuget.org/packages/CocosSharp.MacOS/)
* Mac package

[CocosSharp for Android](https://www.nuget.org/packages/CocosSharp.Android/)

[CocosSharp for iOS](https://www.nuget.org/packages/CocosSharp.iOS/)

[CocosSharp WP8](https://www.nuget.org/packages/CocosSharp.WindowsPhone8/)

[CocosSharp DX](https://www.nuget.org/packages/CocosSharp.WindowsDX/)

[CocosSharp Windows RT](https://www.nuget.org/packages/CocosSharp.Windows8/1.0.0)

# 100% Portable Class Library

NuGet does not really offer an option to select the kind of backend to use with your package, so when it comes to the backend, we had to split the PCL offerings for the .NET 4.0/.NET 4.5 profile that best matches your deployment target.

Currently this mean choosing one of the Windows backends or the Mac.   In the following list, this contains the name of the package and the list of platforms supported by this package.

[CocosSharp PCL for Mac](https://www.nuget.org/packages/CocosSharp.PCL.Shared.MacOS/)
* PCL
* Mac
* iOS 
* Android 

[CocosSharp PCL](https://www.nuget.org/packages/CocosSharp.PCL.Shared/)
* PCL
* Windows DX
* iOS
* Android
* WP8

[CocosSharp PCL GL](https://www.nuget.org/packages/CocosSharp.PCL.Shared.GL/)
* PCL
* Windows OpenGL
* iOS
* Android
* WP8

[CocosSharp PCL XNA](https://www.nuget.org/packages/CocosSharp.PCL.Shared.XNA/)
* PCL
* XNA
* iOS
* Android
* WP8

