## Starting procedure

* First, a folder will be created within this repository for each team with a fancy name (e.g. _BangladeshGreen_)
* The team leader forks this repository and clone it locally. The team leader set as `upstream` repository https://github.com/UNIZAR-30246-WebEngineering/UrlShortener2015.git
* Import your own fork into eclipse. You must import the _common_ project, the _demo_ project and your project. For example, if your project is _BangladeshGreen_ you must import `UrlShortener2015.common`, `UrlShortener2015.demo` and `UrlShortener2015.BangladeshGreen`. Other projects are optional.
* Create the folder `src\main\java` in your project.
* Copy the contents of `src\main\java` from `UrlShortener2015.demo` into your project.
* Create the folder `src\main\resources` in your project.
* Copy the contents of `src\main\resources` from `UrlShortener2015.demo` into your project.
* Rename the package `urlshortener2015.demo` to your color. For example if your project is _BangladeshGreen_ you must rename it to `urlshortener2015.bangladeshgreen`.
* Copy the file `gradle.build` from `UrlShortener2015.demo` into your project and update the property `mainClassName` in your pgradle.build` file. For example if your project is _BangladeshGreen_ you must set it to `urlshortener2015.bangladeshgreen.Application`.
* Create the `README.md` file in your project folder (e.g. `BangladeshGreen\README.md`) so the Travis-CI status points to `https://travis-ci.org/$TEAM_LEADER_ACCOUNT/UrlShortener2015`. Do not modify the `README.md` file in the root folder!
* Test that your program run using command line (`gradle run`) or within eclipse (either as Java application or as Gradle application).
* Do `$ curl -v -d "url=http://www.unizar.es/" -X POST http://localhost:8080/link` and check that appears a line in the console that contains `u.b.web.UrlShortenerControllerWithLogs`
* The team leader enables _Travis-CI_ to monitor commits in `https://travis-ci.org/$TEAM_LEADER_ACCOUNT/UrlShortener2015`
* The team leader do the first __push__ to the repository. 
* Next, each team member forks the fork of the respective team leader and clone its locally.
* Each team member must set as `upstream` repository the repository of the team leader (i.e. `https://github.com/$TEAM_LEADER_ACCOUNT/UrlShortener2015.git`).

Now you can start to add new functionality to your project.

## Testing your code

If your want to test code using the command line (e.g. the _demo_ project), proceed as follows:

```bash
$> cd demo
$> gradle check
:common:compileJava
:common:processResources UP-TO-DATE
:common:classes
:common:jar
:demo:compileJava
:demo:processResources
:demo:classes
:demo:compileTestJava
:demo:processTestResources UP-TO-DATE
:demo:testClasses
:demo:test
:demo:check

BUILD SUCCESSFUL

Total time: 9.364 secs
```    

## Push & Pull

* Each team member should work in its local repository.
* Periodically, each team member must __push__ its work to its repository in GitHub and then make a __pull request__ for sent your changes to the repository of the team.
* Periodically, each team member must __pull__ from GitHub to fetch and merge changes from remote repositories (your team changes or changes in the original repository).

Do it frequently, as this is one of the factors that will be taken into account in the evaluation of your work.

