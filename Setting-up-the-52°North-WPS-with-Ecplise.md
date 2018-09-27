# Setting up the 52°North WPS with Ecplise

In the following you set up the 52°North WPS by clone the source from github, build it with Eclipse and at the end you can test it while run a servlet container such as Tomcat.


## Prerequisities

You will need to have installed

* Git
* Ecplise IDE for Java Developers
* Apache Tomcat 


## Clone the WPS Git repository

At first you have to clone the WPS Git repository from github to a convencient location to work with it, such as the Eclipse Workspace or somewhere else. To clone you have to open your shell, navigate to the favored location and execute the following command.

```git clone https://github.com/52North/WPS.git```

The WPS Git repository will be cloned in a sub-folder named WPS.

![alt text][GitClone]


## Set up Eclipse

Hereafter you need the __Ecplise EGit__ and __Maven Integration for Ecplise__ plugins. If they are not preinstalled with your Eclipse, install them from the marketplace before continue. You can check your installed software by select __Help > About Eclipse IDE > Installation Details__ .


## Import the WPS project in Eclipse

The repository you cloned from git is a maven project. To build the WPS you first have to import the maven project into Eclipse.

Open Eclipse. If possible start with an empty workspace. Select __File > Import > Maven > Existing Maven Projects__ and click __Next__ .

![alt text][ImportExistingMavenProjects]

Then click on __Browse__ and navigate to the WPS folder that was created by clone the Git repository. Select all projects and click __Finish__ . 

![alt text][SelectMavenProjects]

The Project now should be add to your Package Explorer in Eclipse where __WPS__ is the folder in your workspace. _If you not cloned the git repository in your workspace you create a working set named __52n-wps-parent__ , take this._

![alt text][PackageExplorer]


## Connect the project to Git 

For further works, control if the project in Eclipse is connected to Git by right click on the __WPS__ Folder and go to __Team__ . If it looks like in the following picture the project is connected to Git and you can continue with [build the project](#build-the-project).

![alt text][EclipseGitTeam]

If not, you have click on __Team > Share Project__ select __Git__ and click __Next__ .

![alt text][EclipseGitShareProject]

Check the box __Use or create repository in parent folder or project__ select the project and click __Finish__ .

![alt text][EclipseGitConfigureRepository]

Now the Git functionalities are enabled in Eclipse.


## Build the project

In order to build the WPS, right click on __WPS__ and go to __Run as > Maven install__ . The build will take some time. _It's possible that there are some error massage in the console. Ignore them, this are only tests that failed._ At the end it should be look like this

![alt text][BuildFinished]


## Test the WPS

Now the WPS is build you maybe like to test if it works. For this you have to run Apache Tomcat and open [localhost:8080/manager/](localhost:8080/manager/). 

![alt text][TomcatManager]

Go to __Deploy > WAR file to deploy__ and select the __.war__ file in __... > WPS > 52n-wps-webapp > target__ and deploy it. After it should be listed in the Applications list.

![alt text][TomcatApplications]

You can now open the WPS by [localhost:8080/52n-wps-webapp-3.6.3-SNAPSHOT/](localhost:8080/52n-wps-webapp-3.6.3-SNAPSHOT/) or whichever path the application have and test it.



[//]: # (Ref Images)

[GitClone]: https://andreawietz.github.io/WPS/images/GitClone.png "Clone the WPS Git repository"
[ImportExistingMavenProjects]: https://andreawietz.github.io/WPS/images/ImportExistingMavenProjects.png "Import the WPS Maven Project into Eclipse"
[SelectMavenProjects]: https://andreawietz.github.io/WPS/images/SelectMavenProjects.png "Select the Maven Projects to import"
[PackageExplorer]: https://andreawietz.github.io/WPS/images/PackageExplorer.png "Now it should look like this"
[EclipseGitTeam]: https://andreawietz.github.io/WPS/images/EclipseGitTeam.png "It should look like this"
[EclipseGitShareProject]: https://andreawietz.github.io/WPS/images/EclipseGitShareProject.png "Share the project with git"
[EclipseGitConfigureRepository]: https://andreawietz.github.io/WPS/images/EclipseGitConfigureRepository.png "Configure the Git Repository"
[BuildFinished]: https://andreawietz.github.io/WPS/images/BuildFinished.png "At the end it should be look like this"
[TomcatManager]: https://andreawietz.github.io/WPS/images/TomcatManager.png "Tomcat Web Accplication Manager"
[TomcatApplications]: https://andreawietz.github.io/WPS/images/TomcatApplications.png "Your Applications should be listed in the Application list"