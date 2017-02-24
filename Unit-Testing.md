>In this exercise we will write a unit tests in the myworkcell_core package.

## 1. Motivation

The ROS Scan-N-Plan application is complete and documented.  Now we want to test the program to make sure it behaves as expected. 

## 2. Information and Resources
[Google Test](https://github.com/google/googletest): C++ XUnit test framework

[rostest](http://wiki.ros.org/rostest): ROS wrapper for XUnit test framework

## 3. Scan-N-Plan Application: Problem Statement
We have completed and and documented our Scan-N-Plan program.  We need to create a test framework so we can be sure our program runs as intended after it is built. Your goal is to create the unit test frame work and write a few tests. 

## 4. Scan-N-Plan Application: Guidance

### 4.1 Write test

 1. Create a `test` folder in the myworkcell_core/src folder. In the workspace directory:
```
catkin build
source devel/setup.bash
roscd myworkcell_core
mkdir src/test
```
 2. Create utest.cpp file in the `myworkcell_core/src/test` folder:
```
touch src/test/utest.cpp
```
 3. Open utest.cpp in QT and 