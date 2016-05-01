Kevin will currently not build correctly using eclipse because the database is not referenced in the correct location. Logging will also not output to the correct location if you do an eclipse build.

To do a proper build follow these steps:

1. cd <Base Project Dir>/Project/build/

2. run ./build.sh in one of the following ways:

*     ./build.sh debug //Cleans -> Builds -> and runs in debug mode which will output information to the console.

*     ./build.sh release //Cleans -> Builds -> and runs in release mode which will output information to log.txt

*     ./build.sh run //runs in debug mode NO BUILD.

*     ./build.sh clean //Cleans the working build.

The output from a build will be placed in <Base Project Dir>/Project/build/output/ and will create an executable jar file called app.jar.
