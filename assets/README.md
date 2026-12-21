# Personal Library

## Overview
Personal Library is a mobile Android application which tracks user experiences with media.

Media is considered to come in four different media types: book, article, multimedia, and assignment.
These media types are each handled slightly differently from the other, but are stored into a single
media table. The way users interface with this table, however, makes it feel as though there are
four separate tables.

Users are able to run queries against the data they've recorded to glean insights into their reading,
watching, and studying habits.

## Features
There are three distinct features of this application:

1. Users may enter individual media records.
2. Users may use a predefined method to populate their records with a batch destructible seed records.
3. Users may run reports against the data they've collected.

## Tech Stack
This is an Android mobile application built to run on Android 8.0+.

Application files are primarily written in Java and XML.

This application uses the Room 2.8.5 framework, which is compatible with Android Java
and abstracts over an SQLite database.

Build automation is done using Gradle.

Dependency versioning makes use of a libs.versions.toml file.

This application makes use of viewBinding and dataBinding. See app.build.gradle.kts for details.


## Getting Started

### Prerequisites

Most notably, this application uses:

 - Android SDK 37
 - Java 17
 - JVM 25

Review the libs.versions.toml and app Gradle files for further dependency versions for this project.

### Installation
Clone the repository from: 

### Usage
Use your preferred method for running Android applications.

#### Internet connected Android mobile device
1.	Open your web browser and navigate to the Hosting Website at the link provided.
2.	Tap the “Download Personal Library” button.
3.	You will need to grant permissions to the application to run on your device.
    To review the codebase prior to installation, visit the GitLab repository at the link provided.
4.	You may need to modify your device settings to install an app from the browser.
    If this is the case, follow the prompted directions to allow these permissions.
5.	Select “Install”.
6.	You may now navigate to your Personal Library and begin.


#### Internet connected desktop device:

1.	Open your web browser and navigate to the Hosting Website at the link provided.
2.	Tap the “Download Personal Library” button.
3.	Locate the downloaded APK file and install the application.
4.	You will need to grant permissions to the application to run on your device.
    To review the codebase prior to installation, visit the GitLab repository at the link provided.
5.	Open your Personal Library application in Android Studio.
6.	You may now spin up your virtual device(s) and run your Personal Library.
    Alternatively, you may run the application from Android Studio on your personal device,
    though the instructions to do so are beyond the scope of these instructions.

### Project Structure
#### Java
##### Data
The files in the "data" folder are responsible for interfacing with the database.

- The "dao" folder contains data access objects and their supporting classes.
- The "database" folder contains the database builder, repository, additional report logic,
  and seed data to populate static tables.
- The "entity" folder models the database.
- The "sample" folder contains the logic to algorithmically seed user input data.
- The "validation" folder contains the validation logic which enforces data security and integrity
  rules.
- The "Converters.java" file supports the SQLite database in handling non-standard datatypes - 
  specifically the LocalDate type.

##### UI
The files in the "ui" folder provide interface logic and algorithmically inflates the application
using navigation arguments.

- The "home" folder contains the backend logic that supports the home screen.
- The "media" folder contains the backend logic that supports most screens, including CRUD
  and data reporting screens.
- The "select_media" folder contains the backend logic that supports the media type selection menu
  which allows users to enter, modify, and report on non-book media.

##### Other Java files
"Database.java" implements DAOs into the database instance.

"MainActivity.java" contains the backend logic to inflate fragment layouts to make the application
feel as though users are navigating to separate pages or screens.

#### XML
##### drawable
This folder contains the vectors used to generate graphics for the application including icons
and logos. Attributions are included for icon authors in the source code of each vector graphic.

##### layout
This folder contains the markup language describing what elements to depict in the application.
Note that these layout files are dependent on values from the "values" folder.

##### menu
This folder contains the markup language describing how to depict the bottom navbar
and top action menu.

##### navigation
This folder contains the file which describes how fragment views redirect to one another, along with
the navigation arguments which are used to provide access to different media types for users.

##### values
This folder contains the files which describe the static values used in the application, such as
strings, format strings, colors, themes, and reused dimensions.

#### AndroidManifest.xml
This file describes the launch behavior of the app and wires activity_main.xml to populate on load.

### Contribution
Public contribution to this project is not possible at this time.

### License
This project was developed as part of the B.S. Software Engineering (Java) Capstone project by a
student at WGU, Western Governors University. As this work product is the property of WGU, ownership
is retained by the institution.

### Contact
Student #: 009272539
email: cpars80@wgu.edu