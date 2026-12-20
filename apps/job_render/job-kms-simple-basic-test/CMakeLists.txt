cmake_minimum_required(VERSION 3.25)
project(job-kms-simple-basic-test
    VERSION 0.1
    DESCRIPTION "Test simple KMS framebuffer rendering using JobRender"
    LANGUAGES CXX
)

add_executable(job-kms-simple-basic-test
    main.cpp
)

target_compile_options(job-kms-simple-basic-test PRIVATE
    -freflection
    -fcontracts
)

target_link_options(job-kms-simple-basic-test PRIVATE
    -fcontracts
)

set_target_properties(job-kms-simple-basic-test PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(job-kms-simple-basic-test PRIVATE
    Threads::Threads
    atomic
    Job::Core
    Job::Threads
    Job::IO
    Job::Render
    PkgConfig::LibDrm
    PkgConfig::LibInput
    PkgConfig::LibUdev
)

install(TARGETS job-kms-simple-basic-test
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)