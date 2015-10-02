# Introduction
**DISCLAIMER:** *this tutorial was written by the members of the Duality community using an early pre-release version of Duality v2.0. Some of the described steps and conditions may have changed since then.*

Compiling Duality on MonoDevelop is entirely possible. However, you just need to do a few tweaks to the solution, and some of its projects, in order to compile the source.

## Compiling
Before you start compiling Duality, you have to choose which projects you're going to compile. Failing to do so will result in a cyclic dependency not supported error. This is the most important step, so, read carefully and pay attention.

After you've opened **Duality.sln**, right-click on it and click **Options**.
This window should pop-up shortly after you've clicked the button:

![](https://imgrush.com/uOw1Llqxy2I5.png)

In the **Build** tab, click **Configurations**, and then **Configuration Mappings**.

![](https://imgrush.com/E4M90TkcrB3Q.png)

Scroll down until you find **DynamicLighting**. Disable the entry that is underneath the **DaulStickSpaceShooter** entry.

![](https://imgrush.com/9WdCfUVHBe7y.png)

After you've done all the steps above, you can build the solution by pressing **F8**, or by right-clicking the solution and clicking **Build Duality**.
Probably you'll get 2 or 3 errors like this: `The OutputPath property is not set for project 'DualStickSpaceShooter.csproj'.` This is an error caused by the MSBuild build engine. Luckily for us, MonoDevelop has an option to disable the MSBuild build engine to build specific projects.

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