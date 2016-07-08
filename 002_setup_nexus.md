### Starting point
At work we have a Sonatype Nexus server to work as our office maven repository. Generally this is a really useful thing, but to use the same technique at home it needs imo to much resources. In best case you need a second server or if it is installed on the working machine (in my case a notebook) it runs in background, needs disk space and is seldom used.

To avoid the disadvantages of additional resources I used in earlier a maven styled file system repository. 
```
// example from build.gradle
repositories {
    maven {
        url "${System.getenv('HOME')}/myMavenRepos"
    }
    mavenCentral()
}
```

This works in most cases but for instance I can't included the repository in IntelliJ. It seems there is a URL as repository needed. I also didn't like the fact that the file repository differs from the procedure I develop at work.   

###Prepare
At first I looked for a suitable docker image and found this one on [Docker Hub](https://hub.docker.com/r/sonatype/nexus/).
The image is well documented and has a option to move your container persistent data to a individual folder in my file system.
 
I can't remember the endless command line parameters of docker and I want also easy reproduce the needed actions, so I need to write some start scripts.

```
mkdir -p ~/prog/docker/nexus/bin
touch ~/prog/docker/nexus/bin/startNexus.sh
touch ~/prog/docker/nexus/bin/stopNexus.sh
chmod u+x ~/prog/docker/nexus/bin/*.sh

# content of script see below

# start a container from Nexus image - with first start the docker image is loaded from Docker Hub
~/prog/docker/nexus/bin/startNexus.sh
```

After the container is started you can access it in your browser with the following url

`http://localhost:8081`

###Ralated changes in projects
After I got my own nexus at home I switch in my gradle build files to the maven plugin. It allows me to use the normal local maven repository (~/.m2), my docker nexus and for all third party stuff maven central.

```
// content of new build.gradle
/*
 * the following attributes need to be declared in $HOME/.gradle/gradle.properties
    mavenReleaseRepo=http://localhost:8081/content/repositories/releases
    mavenSnapshotRepo=http://localhost:8081/content/repositories/snapshots
    mavenUser=admin
    mavenUserPwd=admin123
    mavenBaseRepo=http://localhost:8081/content/groups/public
 **/

uploadArchives {
    repositories{
        mavenDeployer {
            repository(url: "${mavenReleaseRepo}") {
                    authentication(userName: "${mavenUser}", password: "${mavenUserPwd}")
            }        
            snapshotRepository(url: "${mavenSnapshotRepo}") {
                    authentication(userName: "${mavenUser}", password: "${mavenUserPwd}")
            }        
            pom.version = "${project.version}"
            pom.artifactId = "${project.name}"
            pom.groupId = "${project.group}"        
        }
    }
}

repositories {
    mavenLocal()
    maven {
        url "${mavenBaseRepo}"
    }
    mavenCentral()
}
```

Related to the switch to gradle maven plugin I need to modify my workflow. To make a artifact snapshot available to other projects I can use the local maven repository in ~/.m2

```gradle install```

To publish a release to nexus I use

```gradle upload```

The maven plugin choose the target repostitory automatic. If there is 'SNAPSHOT' substring in the project version the defined snapshot repository is used.

[Example code](https://github.com/OkieOth/docker/tree/master/nexus)

###Summary
* All in all easy to install. 
* The use of start and stop scripts seems me more useful than the run of simple docker commands.
* The official standard image from Docker Hub has all you need for development or test environments
* I didn't change the admin password :-/
* It's good to have a nexus to simulate more professional workflows