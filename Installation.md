# Installation
GeckoLib is lightweight and easy to install  
You should download the dev version of the mod, put it in the lib folder of your mod (create it if it is missing)  
And then include it in your build.gradle file  
```gradle
repositories {
    flatDir {
        dirs 'lib'
    }
}

dependencies {
    compile name: "geckolib-forge-1.7.10-3.0.0-dev" //The name of the geckolib file in the lib folder without ".jar"
}
```