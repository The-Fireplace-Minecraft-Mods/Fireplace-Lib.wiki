To use this with your mod, include the following in `build.gradle`:

```
repositories {
  maven {
		name 'Cloth Config'
		url 'https://maven.shedaniel.me/'
	}
	maven {
		name 'Mod Menu'
		url 'https://maven.terraformersmc.com/releases/'
	}
}
dependencies {
  modCompileOnly "dev.the-fireplace:Fireplace-Lib:${project.fireplacelib_version}:api"
  modRuntimeOnly "dev.the-fireplace:Fireplace-Lib:${project.fireplacelib_version}"
  // Annotation Processor is only required if you're going to create your own Dependency Injections using @Implementation
  annotationProcessor "dev.the-fireplace:Annotated-DI:${project.annotateddi_version}:processor"
}
```
And in `gradle.properties`:
```
fireplacelib_version=<mod version>+<minecraft version>
# Only required if you're going to create your own Dependency Injections using @Implementation
annotateddi_version=<mod version>+<minecraft version>
```