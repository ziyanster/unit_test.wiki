1. the project is to provide a set of unit test tools based on gtest and gmock.

2. the basic solution: 
    Build Target Source codes into a static library.
    Link Unit Test Codes with the library to generate unit_test. 
 
3. every component want to use these unit test tools, please follow the following folder layout.

    └── Test
    └── UnitTest
        ├── CMakeLists.txt
        ├── CProcessItem_Test.cpp
        ├── UnitTestMain.cpp
        └── Stubs 
