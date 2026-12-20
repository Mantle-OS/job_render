cmake_minimum_required(VERSION 3.25)

project(job-kms-damage-quadrant-test
    VERSION 0.1
    DESCRIPTION "Test KMS framebuffer quadrant damage using DRM damage clips"
    LANGUAGES CXX
)

add_executable(job-kms-damage-quadrant-test
    main.cpp
)

target_compile_options(job-kms-damage-quadrant-test PRIVATE
    -freflection
    -fcontracts
)

target_link_options(job-kms-damage-quadrant-test PRIVATE
    -fcontracts
)

set_target_properties(job-kms-damage-quadrant-test PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(job-kms-damage-quadrant-test PRIVATE
    Threads::Threads
    atomic
    Job::Core
    Job::Threads
    Job::IO
    Job::Render
    PkgConfig::LibDrm
    PkgConfig::LibInput
    PkgConfig::LibUdev
    # PkgConfig::Harfbuzz
    # PkgConfig::XkbCommon
)

if(TARGET PkgConfig::OpenGl)
    target_link_libraries(job-kms-damage-quadrant-test PRIVATE PkgConfig::OpenGl)
endif()

install(TARGETS job-kms-damage-quadrant-test
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)