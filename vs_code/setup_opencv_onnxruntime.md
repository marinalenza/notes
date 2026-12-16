# How to Setup OpenCV and ONNX Runtime

## 1. Install Visual Studio
Install Visual Studio Code with *Desktop development with C++*, this gives you:
- MSVC compiler
- Windows SDK
- CMake support
Verify in the command line by typing:
`cl`

## 2. Install VS Code extensions
Install:
- C/C++
- CMake Tools
- CMake

## 3. Download OpenCV
Download the Windows prebuilt package (it contains subfolders build, include, x64>vc17)

##  4. Download ONNX Runtime
Download the C/C++ package (CPU or GPU)
Example:
`C:\Libraries\onnxruntime`
It should contain include, lib, bin

## 5. Add DLL Folders to PATH
Add those directories to your Windows PATH:
`C:\Libraries\opencv\build\x64\vc17\bin`
and
`C:\Libraries\onnxruntime\bin`
Restart VS Code after

## 6. Create the Project
Suggest Folder Structure
```
PoseProject/
│
├── CMakeLists.txt
├── main.cpp
├── models/
│      pose.onnx
├── build/
└── .vscode/
       settings.json
```

## 7. Write CMakeLists.txt
For example:
```
cmake_minimum_required(VERSION 3.10)

project(opencvexamples)

  

set(CMAKE_CXX_STANDARD 17)

  

find_package(OpenCV REQUIRED)

find_package(onnxruntime CONFIG REQUIRED)

  

add_executable(app

    src/main.cpp

    src/input/camera/camera.cpp

    src/preprocessing/frameprocessor.cpp

    src/visualization/display/display.cpp

    )

  

target_include_directories(app PRIVATE src)

  

target_link_libraries(app PRIVATE onnxruntime::onnxruntime ${OpenCV_LIBS})
```

## 8. Configure VS Code
Create
`.vscode/settings.json`
For example:
```
{

  "cmake.configureSettings": {

    "OpenCV_DIR": "C:/opencv/build/x64/vc16/lib",

    "CMAKE_TOOLCHAIN_FILE": "C:/vcpkg/scripts/buildsystems/vcpkg.cmake"

  }

}
```

## 9. Build
### 9.1. First Time or after modifying CMake List
1. Select Kit (>CMake: Select Kit): Visual Build Tool amd64
2. Configure (>CMake: Configure)
3. Build (>CMake: Build)
### 9.2. After editing code
1. Build (>CMake: Build)
2. Run (type cd build and then .\app.exe on terminal from build directory)

## 10. Test OpenCV
```
cv::Mat image = cv::imread("image.jpg");

cv::imshow("Image", image);

cv::waitKey();
```

## 11. Test ONNX Runtime
```
Ort::Env env(ORT_LOGGING_LEVEL_WARNING, "test");
```

## 12. Load Model
```
Ort::Session session(
    env,
    L"models/pose.onnx",
    session_options
);
```

## 13. GPU acceleration
For the RTX 5000, using the GPU build of ONNX Runtime, enable CUDA:
```
OrtCUDAProviderOptions cuda_options;

session_options.AppendExecutionProvider_CUDA(cuda_options);
```

For CUDA, the dll need to be copied manually to the build folder:
- cudnn_adv64_9.dll
- cudnn_cnn64_9.dll
- cudnn_engines_precompiled64_9.dll
- cudnn_engines_runtime_compiled64_9.dll
- cudnn_ext64_9.dll
- cudnn_engines_tensor_ir64_9.dll
- cudnn_ext64_9.dll
- cudnn_graph64_9.dll
- cudnn_heuristic64_9.dll
- cudnn_ops64_9.dll
- onnxruntime.dll
- onnxruntime_providers_cuda.dll
- onnxruntime_providers_shared.dll
