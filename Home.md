Welcome to the Paint Pallet wiki! Here is a quick guide to installing the dependency:

# Installation
settings.gradle at end of repositories
~~~gradle
dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
~~~
and then add the dependency
~~~gradle
dependencies {
	        implementation 'com.github.Neoloxal:PaintPalletLib:Tag'
	}
~~~