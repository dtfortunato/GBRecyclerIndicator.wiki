Welcome to the GBRecyclerIndicator wiki!
# How to import dependency

On root `build.gradle` file add this line:

`allprojects {`
    `repositories {`
        `jcenter()`
       `maven { url "https://jitpack.io" }`
    `}`
`}`

On `<ProjectName>/src/builde.gradle` add this line on _dependencies_:

`compile 'com.github.dtfortunato:GBRecyclerIndicator:1.0'`
