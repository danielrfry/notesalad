if(POLICY CMP0135)
    cmake_policy(SET CMP0135 NEW)
endif()

include(FetchContent)
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip
  URL_HASH SHA256=f179ec217f9b3b3f3c6e8b02d3e7eda997b49e4ce26d6b235c9053bec9c0bf9f
)
# For Windows: Prevent overriding the parent project's compiler/linker settings
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

# Prefer the fetched headers over any system installation of Google Test.
set_target_properties(gtest gtest_main gmock gmock_main PROPERTIES
    INTERFACE_SYSTEM_INCLUDE_DIRECTORIES ""
)

add_executable(
    libnotesaladcore_test
    MIDI/OPL/OPLParamInfo.cpp
    MIDI/OPM/OPMParamInfo.cpp
    MIDI/SD1/SD1ParamInfo.cpp
    MIDI/MIDIDriver.cpp
    MIDI/MIDIParser.cpp
    MIDI/PatchSerialization.cpp
    MIDI/TestTone.cpp
    OPL/OPLReadWriteDeviceBase.cpp
    SD1/SD1Utils.cpp
    7BitEncoding.cpp
)
set_target_properties(libnotesaladcore_test PROPERTIES EXCLUDE_FROM_ALL 1 EXCLUDE_FROM_DEFAULT_BUILD 1)
target_link_libraries(
    libnotesaladcore_test
    PUBLIC
    gmock_main
    notesaladcore
)

include(GoogleTest)
gtest_discover_tests(libnotesaladcore_test)
