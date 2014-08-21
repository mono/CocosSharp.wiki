# What is Resolution Policy?

The Resolution Policy of a Scene determines how the Scene will be updated to fill its content.

You can set the Design Resolution Policy on the ApplicationDelegate:

        public override void ApplicationDidFinishLaunching(CCApplication application, CCWindow mainWindow)
        {
            mainWindow.SetDesignResolutionSize(960, 640, CCSceneResolutionPolicy.ShowAll);
        }

The above piece of code will scale your content to fit 960,640 resolution and the default SceneResolutionPolicy of your Scenes will be ShowAll.

The SceneResolutionPolicy can be overridden on a per scene basis within the layer that is associated.

        public override void AddedToScene()
        {
            Scene.SceneResolutionPolicy = CCSceneResolutionPolicy.NoBorder;
        }  

### Examples Pending:

There are 6 different Policies:

## Exact fit
The entire application is visible in the specified area without trying to preserve the original aspect ratio. Distortion can occur, and the application may appear stretched or compressed.

This is the default resolution policy unless overridden.

## No Border
The entire application fills the specified area, without distortion but possibly with some cropping, while maintaining the original aspect ratio of the application.

## Show All
The entire application is visible in the specified area without distortion while maintaining the original aspect ratio of the application. Borders can appear on two sides of the application.

## Fixed Height
The width parameter of the design resolution size is ignored and recalculated based on the height of the accumulated layers VisibleBounds and the aspect ratio of the device.

The entire application is visible without distortion. However developers must make sure that they design their UI to match different aspect ratios.

Using this resolution policy will give you a different window width across devices, the window height is fixed. The visible bounds will start at 0/0.

## Fixed Width
This mode works the same as the Fixed Height Policy. The difference is, that this mode will ignore the height of the design resolution size and recalculate the height depending on the device aspect ratio.

While the Fixed Height Policy is useful for landscape games, you may want to prefer this resolution policy for portrait games.

## Custom
With this policy it is up the the developer to set the Viewport of the scene themselves.  This gives the developers the ability to define their own policy within the application.
