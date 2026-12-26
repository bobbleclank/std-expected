FetchContent_MakeAvailable(googletest)

add_executable(test_bcexpected)
target_sources(test_bcexpected
  PRIVATE
    bad_expected_access_test.cpp
    copy_assign_base_test.cpp
    copy_base_test.cpp
    expected_constexpr_test.cpp
    expected_test.cpp
    expected_void_constexpr_test.cpp
    expected_void_test.cpp
    move_assign_base_test.cpp
    move_base_test.cpp
    operations_base_test.cpp
    storage_base_test.cpp
    unexpected_constexpr_test.cpp
    unexpected_test.cpp
  PRIVATE
    FILE_SET HEADERS
    FILES
      arg.h
      comp.h
      con.h
      obj.h
      obj_constexpr.h
      obj_implicit.h
      obj_throw.h
      obj_trivial.h
      state.h
      union_access.h
)
target_link_libraries(test_bcexpected
  PRIVATE
    bcexpected_warnings
    bcexpected
    GTest::gtest_main
    GTest::gtest
)
target_compile_features(test_bcexpected
  PRIVATE
    cxx_std_23
)

add_test(
  NAME test_bcexpected
  COMMAND test_bcexpected
)
