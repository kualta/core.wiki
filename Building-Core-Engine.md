## Cloning the repository  
First you need to clone **Core Engine** with 
```console
git clone https://github.com/lectroMathew/Core
```
You can also download `zip` archive using your browser on the main repo page.  

Move the cloned/unziped folder to your project libraries folder. For this example we'll use `lib/Core`

## Prerequisites
Before proceeding, make sure you have this installed on your system: 
-  [Vulkan SDK](https://vulkan.lunarg.com/sdk/home) v1.2+

## Building with CMake
CMake is a powerful tool to build differnt kinds of software, **Core Engine** is not an exception.
In the main repo you'll find `CMakeLists.txt`, that's where the magic happens. Feel free to have a look at the build options available there.

To add **Core Engine** to your project you have to create your own `CMakeLists.txt` in your project's directory and add `lib/Core` as subdirectory there. This will let CMake know there's another `CMakeLists.txt` waiting for it in the `lib/Core` folder.

**Windows building remark:** Windows might have hard time finding SDL2.dll, so it's important to specify `CMAKE_RUNTIME_OUTPUT_DIRECTORY` to be the same, as your executable

Here's the minimal example of your `CMakeLists.txt`:  
```cmake
cmake_minimum_required(VERSION 3.16)
project(MyProject VERSION 0.0.1 DESCRIPTION "My Awesome Core Engine project")

# Specify output directories
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/out)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/out)

# Create a target if you don't have one already. 
add_executable(main src/main.cpp)

add_subdirectory(lib/Core)
target_link_libraries(main PUBLIC core)
```

Congratulations, now **Core Engine** will be built and added to your project as library dependency.
  
***

Continue reading: [Quick Start](https://github.com/lectroMathew/Core/wiki/Quick-Start-guide) guide