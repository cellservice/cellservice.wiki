## Pre-requisites
* Your project should build under Android Studio / Gradle

## Steps
1) Set submodule

    cd <project_root>
    mkdir -p libraries
    git submodule add -b master https://github.com/datagiraffe/cellservice.git libraries/cellservice
    git submodule update --init --recursive

2) Edit settings.grade, so that it looks something like this: (if your app is called 'app')

    include ':app', ':cellservice'
    project(':cellservice').projectDir = new File('libraries/cellservice/cellservice')

3) Open <project_root>/app/build.gradle and add to the dependencies block:

    compile project(':cellservice')

4) Run Tools / Android / Sync Project with Gradle files

## Example

See [this repository](https://github.com/datagiraffe/cellservicedemo), and specifically [this commit](https://github.com/datagiraffe/cellservicedemo/commit/f2dd6b0e7c65454673ba40f7a7d31bddc308eb40).