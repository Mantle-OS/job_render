cmake_minimum_required(VERSION 3.25)
project(JobRender
    VERSION 0.0.1
    LANGUAGES CXX
)

option(BUILD_SHARED_LIBS "Build shared libraries" ON)

# [graphics APIs]
option(JOB_BUILD_OPENGL "Build OpenGL support" ON)
option(JOB_BUILD_VULKAN "Build Vulkan support" ON)

# [render backends]
option(JOB_BUILD_RENDER_FB "Build the Linux framebuffer backend for job_render" ON)
option(JOB_BUILD_RENDER_KMS "Build the KMS/DRM backend for job_render" ON)

option(JOB_BUILD_RENDER_WAYLAND "Build the Wayland backend for job_render" ON)
option(JOB_BUILD_RENDER_WAYLAND_CLIENT "Build the Wayland client for job_render" ON)
option(JOB_BUILD_RENDER_WAYLAND_SERVER "Build the Wayland server for job_render" ON)

include(CheckCXXCompilerFlag)
include(CheckSourceCompiles)
include(GenerateExportHeader)
include(GNUInstallDirs)
include(CheckIPOSupported)
include(CMakePackageConfigHelpers)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

check_ipo_supported(RESULT has_ipo OUTPUT output)
if(has_ipo)
    message(STATUS "IPO/LTO is supported: enabling")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
else()
    message(WARNING "IPO/LTO is not supported: ${output}")
endif()

# [dependencies]
find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)

if(NOT TARGET Job::Core)
    find_package(JobCore CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Threads)
    find_package(JobThreads CONFIG REQUIRED)
endif()

if(NOT TARGET Job::IO)
    find_package(JobIO CONFIG REQUIRED)
endif()

# [input dependencies]
pkg_check_modules(XkbCommon REQUIRED IMPORTED_TARGET xkbcommon)
pkg_check_modules(LibInput  REQUIRED IMPORTED_TARGET libinput)
pkg_check_modules(LibUdev   REQUIRED IMPORTED_TARGET libudev)
pkg_check_modules(LibEvdev           IMPORTED_TARGET libevdev)

set(HAS_LIBINPUT ${LibInput_FOUND})
set(HAS_UDEV ${LibUdev_FOUND})
set(HAS_LIBEVDEV ${LibEvdev_FOUND})

# [text dependencies]
pkg_check_modules(FreeType REQUIRED IMPORTED_TARGET freetype2)
pkg_check_modules(Harfbuzz REQUIRED IMPORTED_TARGET harfbuzz)

# [feature definitions]
set(JOBRENDER_COMPILE_DEFINITIONS
    JOB_HAS_LIBINPUT=1
    JOB_HAS_UDEV=1
)

if(HAS_LIBEVDEV)
    list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_HAS_LIBEVDEV=1)
endif()

# [graphics API discovery]
if(JOB_BUILD_OPENGL)
    pkg_check_modules(OpenGl REQUIRED IMPORTED_TARGET gl)
    pkg_check_modules(GlesV2 REQUIRED IMPORTED_TARGET glesv2)

    list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_HAS_OPENGL=1)
endif()

if(JOB_BUILD_VULKAN)
    pkg_check_modules(VulkanLoader REQUIRED IMPORTED_TARGET vulkan)

    list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_HAS_VULKAN=1)
endif()

# [render capabilities]
set(HAS_RENDER_BACKEND OFF)
set(HAS_DRM            OFF)
set(HAS_DRI            OFF)
set(HAS_EGL            OFF)
set(HAS_GBM            OFF)
set(HAS_3D_GFX         OFF)
set(HAS_SIMPLE_KMS     OFF)
set(HAS_FULL_KMS       OFF)
set(HAS_WAYLAND        OFF)

# [framebuffer discovery]
if(JOB_BUILD_RENDER_FB)
    list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_FB=1)
    set(HAS_RENDER_BACKEND ON)
endif()

# [DRM / DRI / EGL / GBM discovery]
if(JOB_BUILD_OPENGL OR
   JOB_BUILD_VULKAN OR
   JOB_BUILD_RENDER_KMS OR
   JOB_BUILD_RENDER_WAYLAND)

    pkg_check_modules(LibDrm REQUIRED IMPORTED_TARGET libdrm)
    pkg_check_modules(LibDri          IMPORTED_TARGET dri)
    pkg_check_modules(LibEgl          IMPORTED_TARGET egl)
    pkg_check_modules(LibGbm          IMPORTED_TARGET gbm)

    set(HAS_DRM ${LibDrm_FOUND})
    set(HAS_DRI ${LibDri_FOUND})
    set(HAS_EGL ${LibEgl_FOUND})
    set(HAS_GBM ${LibGbm_FOUND})

    if(HAS_EGL AND HAS_GBM AND HAS_DRM)
        set(HAS_3D_GFX ON)
    endif()
endif()

# [KMS discovery]
if(JOB_BUILD_RENDER_KMS)
    if(HAS_DRM)
        set(HAS_SIMPLE_KMS ON)
        set(HAS_RENDER_BACKEND ON)

        list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_SIMPLE_KMS=1)
    endif()

    if(HAS_3D_GFX)
        set(HAS_FULL_KMS ON)
        set(HAS_RENDER_BACKEND ON)

        list(APPEND JOBRENDER_COMPILE_DEFINITIONS JOB_FULL_KMS=1)
    endif()
endif()

# [Wayland discovery]
if(JOB_BUILD_RENDER_WAYLAND AND HAS_3D_GFX)
    pkg_check_modules(XWayland      REQUIRED IMPORTED_TARGET xwayland)
    pkg_check_modules(WaylandClient REQUIRED IMPORTED_TARGET wayland-client)
    pkg_check_modules(WaylandCursor REQUIRED IMPORTED_TARGET wayland-cursor)
    pkg_check_modules(WaylandServer REQUIRED IMPORTED_TARGET wayland-server)
    pkg_check_modules(WaylandEgl    REQUIRED IMPORTED_TARGET wayland-egl)

    pkg_check_modules(WaylandProtocols REQUIRED wayland-protocols)
    pkg_get_variable(JOB_WAYLAND_PROTOCOLS_DIR wayland-protocols pkgdatadir)

    # [native Wayland scanner]
    set(JOB_WAYLAND_SCANNER "" CACHE FILEPATH "Path to the native wayland-scanner")

    if(NOT JOB_WAYLAND_SCANNER)
        find_program(JOB_WAYLAND_SCANNER_NATIVE
            NAMES wayland-scanner
            NO_CMAKE_FIND_ROOT_PATH
            REQUIRED
        )

        set(JOB_WAYLAND_SCANNER "${JOB_WAYLAND_SCANNER_NATIVE}"
            CACHE FILEPATH "Path to the native wayland-scanner" FORCE
        )
    endif()

    if(NOT EXISTS "${JOB_WAYLAND_SCANNER}")
        message(FATAL_ERROR "Could not find wayland-scanner: ${JOB_WAYLAND_SCANNER}")
    endif()

    set(JOB_WAYLAND_LIBS
        PkgConfig::XWayland
        PkgConfig::WaylandClient
        PkgConfig::WaylandCursor
        PkgConfig::WaylandEgl
        PkgConfig::WaylandServer
    )

    set(HAS_WAYLAND ON)
    set(HAS_RENDER_BACKEND ON)

elseif(JOB_BUILD_RENDER_WAYLAND)
    message(STATUS "Wayland disabled: DRM, GBM and EGL are required")
endif()

if(NOT HAS_RENDER_BACKEND)
    message(FATAL_ERROR "JobRender requires at least one render backend")
endif()

# [configuration summary]
message(STATUS "JobRender framebuffer: ${JOB_BUILD_RENDER_FB}")
message(STATUS "JobRender DRM:         ${HAS_DRM}")
message(STATUS "JobRender DRI:         ${HAS_DRI}")
message(STATUS "JobRender EGL:         ${HAS_EGL}")
message(STATUS "JobRender GBM:         ${HAS_GBM}")
message(STATUS "JobRender Simple KMS:  ${HAS_SIMPLE_KMS}")
message(STATUS "JobRender Full KMS:    ${HAS_FULL_KMS}")
message(STATUS "JobRender Wayland:     ${HAS_WAYLAND}")
message(STATUS "JobRender OpenGL:      ${JOB_BUILD_OPENGL}")
message(STATUS "JobRender Vulkan:      ${JOB_BUILD_VULKAN}")

add_subdirectory(libs)
add_subdirectory(apps)

# enable_testing()
# add_subdirectory(tests)