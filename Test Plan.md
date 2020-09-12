This test plan was created  and partially automated for issue [#17 Create Test Plan](https://github.com/slothsoft/eclipse-maven-view/issues/17).

**Note:**

- 🗷 are automated tests, ☐ means the test has to be executed manually



## Open

- **Precondition:** none
- **Release Test:** nothing
- **Automated Test:** [OpenTest](https://github.com/slothsoft/eclipse-maven-view/blob/master/de.slothsoft.mavenview.testplan/src/de/slothsoft/mavenview/testplan/OpenTest.java)


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  O.01 | **Open view by dialog**<br><ol><li>Open the selection dialog via _Run → Show View → Other..._</li><li>Search for "Maven"</li><li>Click "Maven" view and "Open"; the view should open without data</li></ol> | 🗷  | 🗷  |
|  O.02 | **Open view by dialog with initial data**<br><ol><li>Create Maven Project</li><li>Open the selection dialog via _Run → Show View → Other..._</li><li>Search for "Maven"</li><li>Click "Maven" view and "Open"; the view should open with that project present</li></ol> | 🗷  | 🗷  |



## Refresh

- **Precondition:** one of the "Open" cases was executed
- **Release Test:** nothing
- **Automated Test:** [RefreshTest](https://github.com/slothsoft/eclipse-maven-view/blob/master/de.slothsoft.mavenview.testplan/src/de/slothsoft/mavenview/testplan/RefreshTest.java)


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  R.01 | **Refresh view**<br><ol><li>Create Maven project</li><li>Click "Refresh" in the view; the view should now have that project present</li></ol> | 🗷  | 🗷   | 
|  R.02 | **Refresh view for Maven launch Config**<br><ol><li>Create Maven launch config</li><li>Click "Refresh" in the view; the view should now have that launch config present</li></ol> | 🗷  | 🗷   | 



## Maven

- **Precondition:** one of the "Open" cases was executed, at least one project is present
- **Release Test:** nothing
- **Automated Test:** [MavenTest](https://github.com/slothsoft/eclipse-maven-view/blob/master/de.slothsoft.mavenview.testplan/src/de/slothsoft/mavenview/testplan/MavenTest.java)


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  M.01 | **Run Maven Build**<br><ol><li>Select one phase</li><li>Click "Run Maven build"; the console should display the phase and the folder of the project</li></ol> | 🗷  | 🗷   | 
|  M.02 | **Run Maven Build with multiple phases**<br><ol><li>Select multiple phases of the same project</li><li>Click "Run Maven build"; the console should display the phases</li></ol> | 🗷  | 🗷   | 
|  M.03 | **Run Maven Build for multiple projects**<br><ol><li>Select multiple phases of multiple projects</li><li>Click "Run Maven build"; there should be multiple consoles</li></ol> | 🗷  | 🗷   | 
|  M.04 | **Run Maven Build for launch config**<br><ol><li>Create a Maven launch config</li><li>Click "Refresh"; the project should have a new node with this launch config</li><li>Select the Maven launch config</li><li>Click "Run Maven build"; there should be a M2E consoles</li></ol> | 🗷  | 🗷   | 



## Preferences

- **Precondition:** none
- **Release Test:** nothing
- **Automated Test:** [PreferencesTest](https://github.com/slothsoft/eclipse-maven-view/blob/master/de.slothsoft.mavenview.testplan/src/de/slothsoft/mavenview/testplan/PreferencesTest.java)


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  P.01.a | **Initial Project Selection - All**<br><ol><li>Create Maven project with module</li><li>Open preferences via _Window → Preferences → Maven → Runs View_</li><li>Select "All projects" for "Initial Project Selection"</li><li>Click "Apply and Close"</li><li>Open view; the view should have both projects</ol> | 🗷  | 🗷   | 
|  P.01.b | **Initial Project Selection - Root**<br><ol><li>Create Maven project with module</li><li>Open view</li><li>Open preferences via _Window → Preferences → Maven → Runs View_</li><li>Select "Root projects only" for "Initial Project Selection"</li><li>Click "Apply" then "Close";the view should have only the parent project</ol> | 🗷  | 🗷   | 
|  P.02.a | **Displayed Phases 1**<br><ol><li>Create Maven project</li><li>Open preferences via _Window → Preferences → Maven → Runs View_</li><li>Select "install" for "Displayed phases"</li><li>Click "Apply and Close"</li><li>Open view; the view should only have one phase</ol> | 🗷  | 🗷   | 
|  P.02.b | **Displayed Phases 2**<br><ol><li>Create Maven project</li><li>Open view</li><li>Open preferences via _Window → Preferences → Maven → Runs View_</li><li>Select "site site-deploy" for "Displayed phases"</li><li>Click "Apply" then "Close"; the view should only have two phases</ol> | 🗷  | 🗷   | 
|  P.09 | **Preferences Default**<br><ol><li>Create Maven project with module</li><li>Open view</li><li>Open preferences via _Window → Preferences → Maven → Runs View_</li><li>Select "Restore Defaults"</li><li>Click "Apply and Close"; the view should have only the parent project and all Maven phases</ol> | 🗷  | 🗷   ||
|  P.10 | **Change Displayed Projects (No Change)**<br><ol><li>Create Maven project with module</li><li>Open the selection dialog via _Change Displayed Projects_</li><li>Do nothing</li><li>Click "OK"; the view should display the same projects as before</li></ol> | 🗷  | 🗷  |
|  P.11 | **Change Displayed Projects (Never)**<br><ol><li>Create Maven project</li><li>Open the selection dialog via _Change Displayed Projects_</li><li>Deselect project</li><li>Click "OK"; the view should not display the project any longer</li></ol> | 🗷  | 🗷  |
|  P.12 | **Change Displayed Projects (Always)**<br><ol><li>Create Maven project with module</li><li>Open the selection dialog via _Change Displayed Projects_</li><li>Select the modules</li><li>Click "OK"; the view should display the module projects</li></ol> | 🗷  | 🗷   


