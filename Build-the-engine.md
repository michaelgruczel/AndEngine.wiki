Welcome to the AndEngine wiki!
This repo is forked from nicolasgramlich/AndEngine

I just make my changes on the because this one is most important one

Build the engine by:

    git clone -b GLES2-AnchorCenter https://michaelgruczel@github.com/michaelgruczel/AndEngine.git
    ./gradlew build

Now you can find the artefact under build/outputs/aar/AndEngine-release.aar

copy it to yoot libs folder and add something like

    repositories {
        ...
        flatDir {
            dirs 'libs'
        }
    }
    ...
    dependencies {
        ...
        compile(name:'AndEngine', ext:'aar')
         ...
    }

to your build.gradle