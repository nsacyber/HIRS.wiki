# HIRS Build Guide

This guide is designed to provide a developer with the information and resources needed to build the HIRS Attestation Certificate Authority (ACA) Server, Trusted Platform Module (TPM) v2.0 Client Provisioners, and the TPM_Module command line tool. In particular, it will cover development environment setup, general instructions for building and packaging the ACA and Provisioners.

## Table of Contents

* [Quick-Start Complete Build](#quick-start-complete-build)
    * [Using the ACA Docker image](#using-the-aca-docker-image)
    * [Dependency Install Commands](#dependency-install-commands)
    * [Building](#building)
    * [Packaging](#packaging)
    * [Installing Packages](#installing)

## Quick-Start Complete Build

This convenience section has been provided to quickly get new developers and their environments setup in the minimal amount of time possible after cloning the HIRS project. Other sections go into more detail regarding the respective sub-projects, and it is highly encouraged that the reader glance through them as well to learn more about the tools and libraries used.

### Using the ACA Docker image

An ACA Docker image is now automatically created for each release. This is the preferred way to run/test and ACA. See the [packages page](https://github.com/orgs/nsacyber/packages?repo_name=HIRS) for a complete list published ACA docker images. 

To download and run the ACA image (can take several minutes): 
```
docker run --name=aca -p 8443:8443 ghcr.io/nsacyber/hirs/aca:latest 
```
To check the container is running: 
```
docker ps  
```

To pull updated aca images:
```
docker pull ghcr.io/nsacyber/hirs/aca:latest
```
Use the following URL for viewing the ACA Portal
```
https:localhost:8443/
```

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install openjdk-17-jdk git 
```

##### RHEL

```
sudo yum install java-1.17.0-openjdk-devel git
```

### Building

For this quick-start guide, the preferred method for building will be described. For additional options in building the project, please read the section corresponding to the sub-project of interest.

#### Building with Gradle Wrapper

1. Clone the HIRS project:
```
git clone 
```
1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew clean build
```

This will automatically download the desired version of Gradle and pull all of the necessary Java dependencies that weren't installed in the previous section on [Development Environment Setup](#development-environment-setup).

### Packaging

Please refer to the section on [General HIRS Packaging](#general-hirs-packaging) for more details.

## HIRS ACA

Most of the HIRS project is written in Java and is built using the Gradle build tool. Each of the sub-projects can be built individually using simple Gradle commands. 

(**NOTE:** These projects are also referred to as `HIRS_AttestationCA` and `HIRS_Provisioner.NET`, respectively.)

### Development Environment Setup

A number of tools should be installed before attempting to build any of the Java-based HIRS sub-projects. Specific instruction is provided regarding Gradle as it pertains to this project.

#### Gradle

The [Gradle Build Tool](https://gradle.org/) is used to generate platform-dependent build files, run tests, and manage deployment packaging. In particular, the HIRS project relies on the Gradle Wrapper to maintain consistent versioning for Gradle across all developers. Presently, the target Gradle version is 8.10, and it is expected that any updates to Gradle files be checked against the Wrapper or, at the very least, the 8.10 version of Gradle to ensure that no change in minimum Gradle version has occurred.

#### Other Tools

* JDK Version 17+

#### Libraries

Due to the nature of Java build tools, Gradle manages all of the dependencies and sub-dependencies needed to build the various Java-based HIRS sub-projects. When a build is performed, it will attempt to check the local Maven package repository. If the packages can't be found there, then it will attempt to reach out to the [central Maven package repo](https://repo.maven.apache.org/maven2/) and/or any other configured package repositories.

If additional repositories are required, then an update needs to be made to the root HIRS `build.gradle` file. Locate the `repositories` script block and add any new repositories as allowed by the [Gradle RepositoryHandler](https://docs.gradle.org/current/dsl/org.gradle.api.artifacts.dsl.RepositoryHandler.html).

#### Dependency Install Commands

The following commands have been provided to quickly install the necessary developer dependencies for known supported environments.

##### Debian

```
sudo apt-get install openjdk-17-jdk wget dotnet-sdk-6.0 git
```

##### RHEL

```
sudo yum install java-1.17.0-openjdk-devel wget dotnet-sdk-6.0 git
```

#### Note on JDK Version

This project makes use of Java 17 coding conventions/features, so any version of Java prior to version 17 is unsupported.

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
./gradlew :clean :build
```

#### Building on the CLI with Gradle

(**IMPORTANT:** Please prefer using the provided [Gradle Wrapper](#building-on-the-cli-with-gradle-wrapper) in all cases. The only instance where direct use of Gradle is advised is when the target system does NOT have internet access to download the Gradle Wrapper's specified version of 2.10.)

1. Navigate to the root of the HIRS project directory.
2. Run the following command to build and test the ACA and TPM v1.2 Provisioner sub-projects:
```
gradle :HIRS_AttestationCA:clean :HIRS_AttestationCA:build
```
### Packaging

No sub-project specific packaging has been provided for the ACA or TPM v1.2 Provisioner. Please refer to the section on [General HIRS Packaging](#general-hirs-packaging) for more details.

## HIRS TPM v2.0 Provisioner.NET

Refer to the [HIRS .NET Provisioner Readme_2.2.pdf](https://github.com/nsacyber/HIRS/blob/master/HIRS_AttestationCAPortal/src/main/webapp/docs/HIRS%20.NET%20Provisioner%20Readme_2.2.pdf) for details on building and installing and configuring the HIRS_Porvisoner.Net application.


### Building

Please ensure the dependencies referenced in the previous [section](#development-environment-setup-1) are installed before attempting to build.

#### Building with Gradle Wrapper

1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew clean build
```

### Packaging
#### Linux
##### RHEL
1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew clean buildRpm
```
##### Debian

1. Navigate to the root of the entire HIRS project.
2. Run the following command:
```
./gradlew clean buildDeb
```

## Installing

### RHEL
To install the ACA on a Redhat or Rocky Linux download the latest rpm from the [release page](https://github.com/nsacyber/HIRS/releases) then run the command
```
sudo dnf install HIRS_AttestationCA*.rpm
```
### Debian
To install the ACA on a Ubuntu Linux download the latest rpm from the [release page](https://github.com/nsacyber/HIRS/releases) then run the command
```
sudo apt-get install ./HIRS_AttestationCA*.deb
```

