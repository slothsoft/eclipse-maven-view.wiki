The Slothsoft Maven View Plug-in recreates IntelliJ IDEA&apos;s Maven View for Eclipse:

![view](readme/view.png)

This allows you to quickly build your projects via Maven without searching for the correct _pom.xml_ or cluttering your launch configurations with all possible scenarios of phases you wish to build.



# How to Use This Plug-in

## Step 1 - Open View

Use the menu _Window -> Show View -> Other.._ to select the view:

![show-view](readme/htu-1-show-view.png)

You can also use "Quick Access" on the top right of the Eclipse IDE, just enter the name "Maven".



## Step 2 - Select Project and Run

You will get an overview of all the projects in the workflow with all Maven phases:

![show-view](readme/htu-2-projects-and-view.png)

Just click one or multiple phases (like "clean" and "install") and click the "Run" button.



## Step 3 - Watch It Go

Pressing the run button will spawn a Maven process like M2E does it:

![show-view](readme/htu-3-maven-console.png)



# Known Problems

- You cannot [#6 add](https://github.com/slothsoft/eclipse-maven-view/issues/6) or [#7 remove](https://github.com/slothsoft/eclipse-maven-view/issues/7) projects from the view
- [#10 Adding / renaming / deleting projects will not refresh view automatically](https://github.com/slothsoft/eclipse-maven-view/issues/10)
- [#11 Only the root projects are displayed on default](https://github.com/slothsoft/eclipse-maven-view/issues/11)
- [#12 Tests are not skippable yet](https://github.com/slothsoft/eclipse-maven-view/issues/12)

If you find another problem, please create an issue [here](https://github.com/slothsoft/eclipse-maven-view/issues/new)!