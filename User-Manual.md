
- [Step 1 - Open View](#step-1---open-view)
- [Step 2 - Select Project and Run](#step-2---select-project-and-run)
- [Step 3 - Watch It Go](#step-3---watch-it-go)

Also on this page: [Additional Features](#additional-features) and [Known Problems](#known-problems)


# Step 1 - Open View

Use the menu _Window -> Show View -> Other.._ to select the view:

![show-view](readme/htu-1-show-view.png)

You can also use "Quick Access" on the top right of the Eclipse IDE, just enter the name "Maven".



# Step 2 - Select Project and Run

You will get an overview of all the projects in the workflow with all Maven phases:

![show-view](readme/htu-2-projects-and-view.png)

Just click one or multiple phases (like "clean" and "install") and click the "Run" button.



# Step 3 - Watch It Go

Pressing the run button will spawn a Maven process like M2E does it:

![show-view](readme/htu-3-maven-console.png)



# Additional Features

## Preferences

Since version 1.1.0, you can open preferences via _Window → Preferences_ and then select _Maven → Runs View_ in the tree to see this page:

![preferences](readme/preferences.png)

- **Initial Project Selection** - which projects to select on default
    - _All projects_ - all Maven projects are displayed
    - _Root projects only_ - only the top-most Maven project of each reactor is displayed
- **Displayed Phases** - which Maven phases to display in the view



## Change Displayed Projects

Since version 1.1.0, you can add additional projects to the Maven view or remove projects:

![change displayed projects](readme/change-displayed-projects.png)

- ☑ - project is _always_ displayed
- ▣ - project is displayed depending on the rules in the preferences
- ☐ - project is _never_ displayed


# Known Problems

- You cannot [#6 add](https://github.com/slothsoft/eclipse-maven-view/issues/6) or [#7 remove](https://github.com/slothsoft/eclipse-maven-view/issues/7) projects from the view
- [#10 Adding / renaming / deleting projects will not refresh view automatically](https://github.com/slothsoft/eclipse-maven-view/issues/10)
- [#12 Tests are not skippable yet](https://github.com/slothsoft/eclipse-maven-view/issues/12)

If you find another problem, please create an issue [here](https://github.com/slothsoft/eclipse-maven-view/issues/new)!