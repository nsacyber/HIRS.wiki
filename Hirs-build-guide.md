# HIRS Build Guide

This guide is designed to provide a developer with the information and resources needed to build the HIRS Attestation Certificate Authority (ACA) Server, Trusted Platform Module (TPM) v1.2 and v2.0 Client Provisioners, and the TPM_Module command line tool. In particular, it will cover development environment setup, general instructions for building and packaging the ACA, Provisioners, and TPM_Module, as well as attempting to note any pitfalls that may be encountered.

## Table of Contents

* [Quick-Start Complete Build](#quick-start-complete-build)
    * [Development Environment Setup](#development-environment-setup)
    * [Building](#building)
    * [Packaging](#packaging)
* [ACA Server and TPM v1.2 Client Provisioner](#aca-server-and-tpm-v12-client-provisioner)
    * [Development Environment Setup](#development-environment-setup-1)
    * [Building](#building-1)
    * [Packaging](#packaging-1)
* [TPM v2.0 Client Provisioner](#tpm-v20-client-provisioner)
    * [Development Environment Setup](#development-environment-setup-2)
    * [Building](#building-2)
    * [Packaging](#packaging-2)
* [TPM_Module](#tpm_module)
    * [Development Environment Setup](#development-environment-setup-3)
    * [Building](#building-3)
    * [Packaging](#packaging-3)
* [General HIRS Packaging](#general-hirs-packaging)
    * [Running the Packaging Scripts](#running-the-packaging-scripts)
* [Installing Packages](#installing-packages)

## Quick-Start Complete Build

This convenience section has been provided to quickly get new developers and their environments setup in the minimal amount of time possible after cloning the HIRS project. Other sections go into more detail regarding the respective sub-projects, and it is highly encouraged that the reader glance through them as well to learn more about the tools and libraries used.

### Development Environment Setup

A number of tools should be installed before attempting to build any of the HIRS sub-projects.

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install openjdk-8-jdk protobuf-compiler build-essential devscripts lintian debhelper cmake make git g++ doxygen graphviz cppcheck liblog4cplus-dev libssl-dev libcurl4-openssl-dev libprotobuf-dev libre2-dev libsapi-dev trousers libtspi-dev
```

**IMPORTANT:** In addition to the above, both tpm2-tss and tpm2-abrmd will need to be built from source in Debian-based environments to build the TPM 2.0 Provisioner. Please see [Building/Installing TPM2-TSS and TPM2-Tools From Source](custom_TPM2SoftwareStack#buildinginstalling-tpm2-tss-and-tpm2-tools-from-source) for more details.

##### RHEL

```
sudo yum install java-1.8.0-openjdk-devel protobuf-compiler rpm-build epel-release cmake make git gcc-c++ doxygen graphviz cppcheck python libssh2-devel openssl libcurl-devel log4cplus-devel protobuf-devel re2-devel tpm2-tss-devel tpm2-abrmd-devel trousers-devel
```

### Building

For this quick-start guide, the preferred method for building will be described. For additional options in building the project, please read the section corresponding to the sub-project of interest.

#### Building with Gradle Wrapper

1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew clean build
```

This will automatically download the desired version of Gradle and pull all of the necessary Java dependencies that weren't installed in the previous section on [Development Environment Setup](#development-environment-setup).

### Packaging

Please refer to the section on [General HIRS Packaging](#general-hirs-packaging) for more details.

## ACA Server and TPM v1.2 Client Provisioner

Most of the HIRS project is written in Java and is built using the Gradle build tool. Each of the sub-projects can be built individually using simple Gradle commands. 

(**NOTE:** These projects are also referred to as `HIRS_AttestationCA` and `HIRS_Provisioner`, respectively.)

### Development Environment Setup

A number of tools should be installed before attempting to build any of the Java-based HIRS sub-projects. Specific instruction is provided regarding Gradle as it pertains to this project.

#### Gradle

The [Gradle Build Tool](https://gradle.org/) is used to generate platform-dependent build files, run tests, and manage deployment packaging. In particular, the HIRS project relies on the Gradle Wrapper to maintain consistent versioning for Gradle across all developers. Presently, the target Gradle version is 2.10, and it is expected that any updates to Gradle files be checked against the Wrapper or, at the very least, the 2.10 version of Gradle to ensure that no change in minimum Gradle version has occurred.

#### Other Tools

* JDK Version 8+
* Protobuf Compiler
* RPM Build (RHEL-based environments)
* Build-essential (Debian-based environments)
* Devscripts (Debian-based environments)
* Lintian (Debian-based environments)
* Debhelper (Debian-based environments)

#### Libraries

Due to the nature of Java build tools, Gradle manages all of the dependencies and sub-dependencies needed to build the various Java-based HIRS sub-projects. When a build is performed, it will attempt to check the local Maven package repository. If the packages can't be found there, then it will attempt to reach out to the [central Maven package repo](https://repo.maven.apache.org/maven2/) and/or any other configured package repositories.

If additional repositories are required, then an update needs to be made to the root HIRS `build.gradle` file. Locate the `repositories` script block and add any new repositories as allowed by the [Gradle RepositoryHandler](https://docs.gradle.org/current/dsl/org.gradle.api.artifacts.dsl.RepositoryHandler.html).

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install openjdk-8-jdk protobuf-compiler build-essential devscripts lintian debhelper
```

##### RHEL

```
sudo yum install java-1.8.0-openjdk-devel protobuf-compiler rpm-build
```

#### Note on JDK Version

This project makes use of Java 8 coding conventions/features, so any version of Java prior to version 8 is unsupported.

### Building

Please ensure the dependencies referenced in the previous [section](#development-environment-setup) are installed before attempting to build.

Two procedures for building with Gradle are described below.

#### Building with the IntelliJ IDE

(**NOTE:** This assumes Gradle to be installed as a plugin in the local IntelliJ installation.)

1. Import the root directory as a project into the [IntelliJ](https://www.jetbrains.com/idea) IDE. It should detect that it's a Gradle Project and that there's a Gradle Wrapper.
2. Click `Build` > `Build Project`

#### Building on the CLI with Gradle Wrapper

Only a few Gradle commands are necessary for building HIRS and its sub-projects. As mentioned in the previous section on [Gradle](#gradle), a Gradle Wrapper is provided and should be preferred when building the project. It's easily spotted as the `gradlew` and `gradlew.bat` files. The following commands use the wrapper. They can be used with Gradle directly, but this is discouraged.

1. Navigate to the root of the HIRS project directory.
2. Run the following command to build and test the ACA and TPM v1.2 Provisioner sub-projects:
```
./gradlew :HIRS_AttestationCA:clean :HIRS_AttestationCA:build :HIRS_Provisioner:clean :HIRS_Provisioner:build
```

#### Building on the CLI with Gradle

(**IMPORTANT:** Please prefer using the provided [Gradle Wrapper](#building-on-the-cli-with-gradle-wrapper) in all cases. The only instance where direct use of Gradle is advised is when the target system does NOT have internet access to download the Gradle Wrapper's specified version of 2.10.)

1. Navigate to the root of the HIRS project directory.
2. Run the following command to build and test the ACA and TPM v1.2 Provisioner sub-projects:
```
gradle :HIRS_AttestationCA:clean :HIRS_AttestationCA:build :HIRS_Provisioner:clean :HIRS_Provisioner:build
```

### Packaging

No sub-project specific packaging has been provided for the ACA or TPM v1.2 Provisioner. Please refer to the section on [General HIRS Packaging](#general-hirs-packaging) for more details.

## TPM v2.0 Client Provisioner

As one of only two C++ components of the project, it is the only sub-project that is built using CMake. As such, this can be built entirely independently of Gradle, but does have a Gradle task that allows for Gradle to manage the CMake build process.

(**NOTE**: This sub-project is also referred to as `HIRS_ProvisionerTPM2`.)

### Development Environment Setup

A number of developer dependencies and tools should be installed before attempting to build this provisioner. Specific instruction is provided regarding CMake as it pertains to this project.

(**NOTE:** Some of these dependencies are not available in the base package repositories of the Host OS. It may be necessary to consult the docs for your corresponding environment to determine if/which repositories manage these dependencies.)

#### CMake

The [CMake](https://cmake.org/) cross-platform development tool suite is used to generate platform-dependent build files, tests, and deployment packages. Currently supported development environments all contain, or have available for installation, the minimum version of CMake 2.8.12. If expansion into new development environments is desired, it must be ensured that this minimum version is installed accordingly. Furthermore, any updates to any of the project CMake files should be cross-referenced with the associated [2.8.12 documentation](https://cmake.org/cmake/help/v2.8.12/cmake.html) to ensure no change in the minimum version has occurred.

#### Other Tools

* Make
* Git
* Gcc-C++
* Doxygen
* GraphViz
* Protobuf Compiler
* CppCheck (Optional)
* Gradle (Optional)
* Python 2 (Optional)

#### Developer Libraries

* SSH2
* OpenSSL
* cURL
* Log4CPlus
* Protobuf
* RE2
* Tpm2-Tss
* Tpm2-Abrmd

In addition to the above libraries, there are several other dependencies managed by CMake, such that an active Internet connection is required to do a complete, clean build of the sub-project.

The optional dependencies listed above will be touched on under the Build process in the next section.

For further information regarding necessary versions of repositories known to host these packages, please consult the `/docs` section of the `HIRS_ProvisionerTPM2` sub-project and find the corresponding development environment. If the Host OS being developed on is not listed, then you may attempt to reference the other guides for necessary minimum versions that must be supplied. Those should be consistent throughout.

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install cmake make git g++ doxygen graphviz protobuf-compiler cppcheck liblog4cplus-dev libssl-dev libcurl4-openssl-dev libprotobuf-dev libre2-dev libsapi-dev
```

**IMPORTANT:** In addition to the above, both tpm2-tss and tpm2-abrmd will need to be built from source in Debian-based environments to build the TPM 2.0 Provisioner. Please see [Building/Installing TPM2-TSS and TPM2-Tools From Source](custom_TPM2SoftwareStack#buildinginstalling-tpm2-tss-and-tpm2-tools-from-source) for more details.

##### RHEL

```
sudo yum install epel-release cmake make git gcc-c++ doxygen graphviz protobuf-compiler cppcheck python libssh2-devel openssl libcurl-devel log4cplus-devel protobuf-devel re2-devel tpm2-tss-devel tpm2-abrmd-devel
```

#### Note on C++ Version

This project makes use of C++11 coding conventions/features. Presently, only the [gcc](https://gcc.gnu.org/) compiler is supported, and only if the version supports C++11; however, if an alternative is required, please consult the [compiler support](http://en.cppreference.com/w/cpp/compiler_support) page to ensure compilation compatibility before attempting [CMake](#cmake) integration.

### Building

Please ensure the dependencies referenced in the previous [section](#development-environment-setup-1) are installed before attempting to build.

Two procedures for building the TPM 2.0 Provisioner with CMake and two with Gradle are described below.

#### Building with the CLion IDE

1. Import the root directory as a project into the [CLion](https://www.jetbrains.com/clion/) IDE.
2. Click `Tools` > `CMake` > `Reset Cache and Reload Project`
3. Click `Run` > `Build`

#### Building on the CLI

1. Navigate to the root of the project directory.
2. Make a build folder.
3. Navigate into the build folder.
4. Run the following command to generate the appropriate make files:
```
cmake ../
```
5. Run the following command to build the executable in the `bin` directory of the build folder:
```
make
```

#### Building with Gradle Wrapper

1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew HIRS_ProvisionerTPM2:fullBuild
```

#### Building with Gradle

(**IMPORTANT:** Please prefer using the provided [Gradle Wrapper](#building-with-gradle-wrapper-1) in all cases. The only instance where direct use of Gradle is advised is when the target system does NOT have internet access to download the Gradle Wrapper's specified version of 2.10.)

1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
gradle :HIRS_ProvisionerTPM2:fullBuild
```

By default, each of these builds will gather additional third-party dependencies, run a style check with `cpplint.py`, run static analysis with `cppcheck`, run the unit test suite, and will generate code documentation (which is placed in the `/docs` directory of the `HIRS_ProvisionerTPM2` sub-project.)

#### Troubleshooting

- With regards to the optional dependencies, Python 2 is required for style checking. If Python 2 is not installed, set the `STYLE_CHECK` option to `OFF` as part of the CMake Command or in the root `CMakeLists.txt` file.

- Additionally, `cppcheck` is used to provide static code analysis. To bypass the static analysis, set the `STATIC_ANALYSIS` option to `OFF` as part of the CMake Command or in the root `CMakeLists.txt` file.

- CMake will fetch additional third-party dependencies from GitHub during a clean build. This will fail if these cannot be retrieved, so please ensure an active Internet connection before building.

- If it is found that CMake is building in an unusual/undesired directory, it's likely that CMake is using a cached target directory in lieu of an implicit target. At this point, look around the local project for a CMakeCache.txt file and delete it to force a cache refresh.

### Packaging

Two methods for packaging have been provided. These are for packaging only the `HIRS_ProvisionerTPM2` sub-project. To package everything at once, see the section on [General HIRS Packaging](#general-hirs-packaging).

#### Packaging Directly with CPack

The CMakeLists is configured to package the project into an RPM using CPack. To build the RPM, navigate to the target build directory and run the following command:
```
cpack
```

This will create the package in the current build directory.

#### Packaging with Package Script

A shell script that does a clean build before packaging the project has been provided under the `/package` directory of the `HIRS_ProvisionerTPM2` sub-project. To build/package in this fashion, simply run the following command:
```
./<path_to_HIRS_ProvisionerTPM2>/package/package.tpm2.<target_runtime_environment>.sh
```

For the above command, `<path_to_HIRS_ProvisionerTPM2>` and `<target_runtime_environment>` are left to be filled in by the user based on their personal development environment and target runtime environment.

Upon completion of the packaging step, it will move the newly created package to the corresponding `package` directory of the root HIRS project. For more information regarding the structure of the root `package` directory, see the section on [Running the Packaging Scripts](#running-the-packaging-scripts).

(**NOTE:** Packaging of the software for a given distribution should be done in the same environment as the target environment. Due to host-system specific, compilation-time targeting of certain system libraries and APIs, cross-platform compilation is not advised and could lead to package installation errors.)

(**NOTE:** The only supported runtime environment is currently CentOS 7. As more support is added, options for packaging in these same two fashions will be added to keep the packaging process consistent throughout.)

## TPM_Module

There is a sub-project within HIRS referred to as the `TPM_Module`. Aside from the [TPM v2.0 Client Provisioner](#tpm-v20-client-provisioner), this is the only other C++ component of the HIRS project. Like the TPM v2.0 Client Provisioner, this can be built entirely independently of Gradle, but does have a Gradle task that allows for Gradle to manage the build process. Unlike the TPM v2.0 Client Provisioner, however, it does not make use of CMake in any way and relies solely on the regular Make tool for building.

### Development Environment Setup

A number of developer dependencies and tools should be installed before attempting to build the TPM_Module.

#### Tools

* Make
* Gcc-C++
* RPM Build (RHEL-based environments)
* Build-essential (Debian-based environments)
* Devscripts (Debian-based environments)
* Lintian (Debian-based environments)
* Debhelper (Debian-based environments)

#### Developer Libraries

* TrouSerS
* Libtspi (Debian-based environments)

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install make g++ build-essential devscripts lintian debhelper trousers libtspi-dev
```

##### RHEL

```
sudo yum install make gcc-c++ rpm-build trousers-devel
```

#### Note on C++ Version

The `TPM_Module` predates the TPM v2.0 Client Provisioner by a number of years, and, as such, it can be safely assumed that if the compiler being used matches the [minimum C++ version](#note-on-c-version) for the TPM v2.0 Client Provisioner, then it is more than capable of building this sub-project.

### Building

Please ensure the dependencies referenced in the previous [section](#development-environment-setup-2) are installed before attempting to build.

At this point, there are two ways to build the `TPM_Module` either directly with Make or indirectly with the Gradle Wrapper using Make behind the scenes. For this sub-project, there are only two targets for Make. One builds the sub-project, and the other cleans it.

#### Building with Make

1. Navigate to the root of the HIRS project.
2. Navigate into the `/tpm_module` directory
3. Run the following command:
```
make
```

#### Building with Gradle Wrapper

1. Navigate to the root of the HIRS project.
2. Run the following command:
```
./gradlew :tpm_module:fullBuild
```

Regardless of which method is used, there should be a `tpm_module` binary in the `/tpm_module` directory under the root of the HIRS project when they finish.

### Packaging

No sub-project specific packaging has been provided for the TPM_Module. Please refer to the section on [General HIRS Packaging](#general-hirs-packaging) for more details.

## General HIRS Packaging

For convenience, several scripts have been provided to simplify packaging the HIRS sub-projects into various formats, such as `.rpm` or `.deb`. Aside from the, [TPM v2.0 Client Provisioner](#packaging-1), these scripts are the only quick means by which to package the HIRS sub-projects that doesn't require manual intervention.

These scripts have been written such that all sub-projects are first compiled, and then converted into the target environment's corresponding package format. Tests are ignored when packaging, so it is not recommended to skip the sub-projects' sections on building if new development has occurred.

(**WARNING:** Before attempting the following commands, please ensure all of the tools and developer libraries are installed as specified in each of the previous "Development Environment Setup" sections.)

### Running the Packaging Scripts

The packaging scripts can be found under the `/package` directory at the root of the HIRS project. This allows for any of them to be run with the following command:
```
./<path_to_HIRS_root>/package/package.<target_runtime_environment>.sh
```

For the above command, `<path_to_HIRS_root>` and `<target_runtime_environment>` are left to be filled in by the user based on their personal development environment and target runtime environment.

Upon completion, the output of the package scripts can be found in the root `/package` directory under the sub-directory corresponding to the target runtime environment's package type. For example, `package.centos.sh` will produce a `/package/rpm` directory to house all of the artefacts produced from invoking that particular package script.

To further delineate between individual sub-projects, the package scripts will move the packages into directories indicating whether the sub-project was Java- or C++-based. For Java sub-projects, the packages are placed into the `/noarch` directory, and for C++ sub-projects, the packages can be found in their `/x86_64` directory.

To clarify using the same `package.centos.sh` example, the complete path to one of the produced RPM files would be: `/<root_HIRS_directory>/package/rpm/RPMS/x86_64/<rpm_name>.rpm`.

## Installing Packages

To install any of the HIRS packages produced via this guide, please refer to the [Installation Notes](installation_notes) for more details.

(**IMPORTANT:** Runtime dependencies may differ from the developer dependencies and tools discussed herein. Please ensure that all of the dependencies specified in the Installation Notes are installed for the packages' corresponding runtime environments.)