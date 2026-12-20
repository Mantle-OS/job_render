cmake_minimum_required(VERSION 3.25)
project(job-fb-basic-test
    VERSION 0.1
    DESCRIPTION "Show a white screen for 5 seconds using job_render and framebuffer"
    LANGUAGES CXX
)

add_executable(job-fb-basic-test
    main.cpp
)

target_compile_options(job-fb-basic-test PRIVATE
    -freflection
    -fcontracts
)

target_link_options(job-fb-basic-test PRIVATE
    -fcontracts
)

set_target_properties(job-fb-basic-test PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(job-fb-basic-test PRIVATE
    Threads::Threads
    atomic
    Job::Core
    Job::Threads
    Job::IO
    Job::Render
)
if(HAS_SIMPLE_KMS OR HAS_FULL_KMS)
    target_link_libraries(job-fb-basic-test PRIVATE PkgConfig::LibDrm)
endif()
install(TARGETS job-fb-basic-test
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)