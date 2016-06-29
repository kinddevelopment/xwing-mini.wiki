These instructions have been greatly inspired by the instructions to setup the developement environment for the [Netty](https://github.com/netty/netty/wiki/Setting-up-development-environment) project.

## Use 64-bit operating system
You must use a 64-bit operating system to contribute to the xwing-mini project.

## Install build tools
The xwing-mini project needs the 64-bit [Oracle JDK 8](http://java.oracle.com/), [Apache Maven](http://maven.apache.org/) and [Git](http://git-scm.com/) to be built so please install those on your machine.

## IntelliJ
You can use whatever development environment you want as long as you follow the coding style but we recommend that you use [IntelliJ IDEA](http://www.jetbrains.com/idea/).

### Use the 64-bit version
Be sure to use the 64-bit version of IntelliJ.

### Code style
The xwing-mini project uses the Google coding conventions from Google Java Style that can be found [here](https://google.github.io/styleguide/javaguide.html). To assure that we adhere to the code style the [CheckStyle-IDEA plugin](https://github.com/jshiell/checkstyle-idea) is used.

Go to Preferences > Plugins > Browse Repositories and search for Checkstyle. You should find the “Checkstyle-IDEA” plugin by james@infernus.org. Click Install and restart IntelliJ when prompted.

Then, go to Preferences > Editor > Code Style, and:

1. Click Manage to manage the code style schemes.
1. Click Import
1. Select CheckStyle Configuration in the "Import from" dialog.
1. Import the configuration file google_checks.xml from the config folder of the xwing-mini project.
1. Note the new name of the new scheme and make sure it's selected back in the preferences window.

### Use Checkstyle for inspections
To add the Checkstyle to the inspections you should go to Preferences > Other Settings > Checkstyle, and:

1. Click the “+” button to add a new configuration file.
1. For description, type "Google Java Style"
1. Load the configuration file google_checks.xml from the config folder of the xwing-mini project.
1. Once loaded, click its checkbox to make it the “active” configuration file.

When you run the IntelliJ inspection tool (Analyze > Inspect Code) any Checkstyle issues will be grouped together in the inspection results. Ensure your modification does not introduce any inspection warning.

## File Header
The following copyright text shall be added to the top of each file.

```plain
/**
 * Copyright ${YEAR} The xwing-mini project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

and then followed by the package name.