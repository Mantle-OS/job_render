cmake_minimum_required(VERSION 3.25)
project(job-kms-basic-test
    VERSION 0.1
    DESCRIPTION "Show a white screen for 5 seconds using job_render and KMS"
    LANGUAGES CXX
)

add_executable(job-kms-basic-test
    main.cpp
)

target_compile_options(job-kms-basic-test PRIVATE
    -freflection
    -fcontracts
)

target_link_options(job-kms-basic-test PRIVATE
    -fcontracts
)

set_target_properties(job-kms-basic-test PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(job-kms-basic-test PRIVATE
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
    target_link_libraries(job-kms-basic-test PRIVATE PkgConfig::OpenGl)
endif()

install(TARGETS job-kms-basic-test
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)