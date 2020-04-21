(Modified from another Project's release process)
This documents describes the steps that a developer has to do, to release a new public version of Constellation (to create a private release you only need to do the "Build a new package" step).
It distinguishes technically between a minor and a major release change. Minor release changes can be used if no changes are done concerning the interfaces of the client and server part of Constellation. A major release prevents the usage of older clients with another major release number, so problems with that are prevented. Otherwise there are no fixed rules when and why to do minor or major releases.

# Development steps

This part describes what to do on the development side to create a new release.

## 1. Updating the version number
Change the version information in [ConstellationVersion.java](https://github.com/constellation-app/constellation/blob/master/Constellation.Common/src/main/java/constellation/utils/ConstellationVersion.java).
Normally CONSTELLATION_VERSION_PATCH for a major and CONSTELLATION_VERSION_MINOR_PATCH for a minor patch.

## 2. Update the version number in the project files (pom.xml) of all Constellation projects

ONLY NEEDED FOR MAJOR RELEASE 

For this change one can use the perl script [version-bump](https://github.com/constellation-app/constellation/blob/master/Utils/version-bump.pl) (doesn't exist yet). If executed it shows the current version number (e.g. "2.0.0") and you are requested to enter the new major version number (e.g. "2.0.1"). The script than automatically updated all the pom.xml files of all projects with the new number.

## 3. Build a new package
The current version will be used in the created zip release file for the client part and should be therefore up-to-date. 
Use the perl script [build-and-package](https://github.com/constellation-app/constellation/blob/master/Utils/build-and-package.pl) (doesn't exist yet) to create a new release zip file. If the script was executed without errors, the new release zip file is saved to your local project directory with the name "Constellation.zip".

## 4. Create a release tag for github

Create a new release tag with the new release number with a name in the form "Constellation_2.0.1V0". The "2.0.0" means the major release number and the "0" behind the "V" indicates the minor release number. This tag is later needed to upload the new release file to github and allow users to download the new release from github.

## 5. Update the Release notes

Go to the [Release-changes](https://github.com/constellation-app/constellation/wiki/Release-changes) wiki page and create the section/page for the new release. Copy the gathered changes from the [Features-and-fixes-not-released-yet](https://github.com/constellation-app/constellation/wiki/Features-and-fixes-not-released-yet) page to the section for the new release. After that reset the Features-and-fixes-not-released-yet page to a initial state.

## 6. Create the release within github

Go to the previously newly created tag for the release and edit the tag. Add a release title (in the form "Constellation_2.0.1V0" and add a link to newly created release wiki page or section in the description field. Upload the release zip file (that needs a little while) and publish the release if the upload is finished.

# Distributing steps

This part describes what to to on the distibution to a Constellation server side, to create a new release.
The steps are based on the current Constellation.de server installation and can vary, if you want to distribute the new version to another server.
