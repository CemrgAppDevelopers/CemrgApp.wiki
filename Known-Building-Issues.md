# Eigen issues 
Error shows as follows: 
```
[ 63%] Performing configure step for 'Eigen'
loading initial cache file /Users/jsolislemus/dev/build/CEMRGapp/ep/tmp/Eigen-cache-Release.cmake
-- Standard libraries to link to explicitly: none
-- Found unsuitable Qt version "5.12.2" from /Users/jsolislemus/installs/Qt/5.12.2/clang_64/bin/qmake
CMake Error at cmake/EigenConfigureTesting.cmake:27 (string):
  string sub-command REGEX, mode MATCH needs at least 5 arguments total to
  command.
```

**Solution** 
Open the `$CEMRG_BUILD/ep/src/Eigen/cmake/EigenConfigureTesting.cmake` file and adding quotations where appropriate to lines `27`, `29` and `31`. 

Lines `22-35` will look as follows:
```CMake
# Overwrite default DartConfiguration.tcl such that ctest can build our unit tests.
# Recall that our unit tests are not in the "all" target, so we have to explicitely ask ctest to build our custom 'buildtests' target.
# At this stage, we can also add custom flags to the build tool through the user defined EIGEN_TEST_BUILD_FLAGS variable.
file(READ  "${CMAKE_CURRENT_BINARY_DIR}/DartConfiguration.tcl" EIGEN_DART_CONFIG_FILE)
# try to grab the default flags
string(REGEX MATCH "MakeCommand:.*-- (.*)\nDefaultCTestConfigurationType" "EIGEN_DUMMY" "${EIGEN_DART_CONFIG_FILE}")
if(NOT CMAKE_MATCH_1)
string(REGEX MATCH "MakeCommand:.*[^c]make (.*)\nDefaultCTestConfigurationType" "EIGEN_DUMMY" "${EIGEN_DART_CONFIG_FILE}")
endif()
string(REGEX REPLACE "MakeCommand:.*DefaultCTestConfigurationType" "MakeCommand: ${CMAKE_COMMAND} --build . --target buildtests --config \"\${CTEST_CONFIGURATION_TYPE}\" -- ${CMAKE_MATCH_1} ${EIGEN_TEST_BUILD_FLAGS}\nDefaultCTestConfigurationType"
       "EIGEN_DART_CONFIG_FILE2" "${EIGEN_DART_CONFIG_FILE}")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/DartConfiguration.tcl" ${EIGEN_DART_CONFIG_FILE2})

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/CTestCustom.cmake.in ${CMAKE_BINARY_DIR}/CTestCustom.cmake)
```

# DCMTK issue `ofstd_tests` 

Make sure you have the following installed: 
``` 
apt-get install libxss1
apt install libnspr4
apt install libnss3
```

Also, check the `DCMTK-Build` folder on cmake. Make sure the following variables are properly set: 

+ `DCMTK_ENABLE_CHARSET_CONVERSION=stdlibc (iconv)`

+ `DCMTK_WITH_ICU=OFF`
