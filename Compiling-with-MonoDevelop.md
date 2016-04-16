# Introduction
**DISCLAIMER:** *this tutorial was written by the members of the Duality community using an early pre-release version of Duality v2.0. Some of the described steps and conditions may have changed since then.*

*Seems like there isn't MonoDevelop for Windows anymore, since Xamarin was acquired by Microsoft.*

Compiling Duality on MonoDevelop is entirely possible. However, you just need to do a few tweaks here and there, in order to compile the source.

## Compiling
To avoid any errors while compiling, edit the **DualityPrimitives.csproj** and change the `ToolsVersion` property to `14.0` or any other supported version.

Compiling Duality in MonoDevelop on Windows should work perfectly, with no errors. Just hit **F8** or right-click on the solution and click **Build Duality**.

In case you get an error like: `The OutputPath property is not set for project 'DualStickSpaceShooter.csproj'.`, check below.
This is an error caused by the MSBuild build engine. Luckily for us, MonoDevelop has an option to disable the MSBuild build engine to build specific projects.

## Disabling the MSBuild build engine for specific projects
Find the project you want to disable the MSBuild engine. In this case, we're going to use the **Steering** project.

Right-click on it, and click **Options**.
![](https://imgrush.com/-KWiDkTBoyx7.png)

In the **Build** tab, select **General**
![](https://imgrush.com/k6qhpBKWKg-N.png)

As you can see, right below **Build Engine**, there is an option that says "Use MSBuild build engine (recommended for this project type)". Uncheck the option, and click **Ok**.

## Notes
* So far, these are the projects that require disabling the MSBuild engine:
 - Steering
 - DualityUpdater
 - DualStickSpaceShooter
* If you've checked out the **[pcl_wip](https://github.com/AdamsLair/duality/tree/pcl_wip)** branch, you'll have to enable the Duality_PCL_WiP project in the **Configuration Mappings** menu.