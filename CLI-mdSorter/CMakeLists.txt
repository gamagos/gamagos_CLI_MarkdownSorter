# (C) Sebastian Fiault 2026

cmake_minimum_required(VERSION 4.0)

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Custom CMake stuff used in this project to 
# streamline things
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

# ==========================================================
# Custom message() function to make CMake output
# prettier and more readable
# ==========================================================
set(CustomMessagePrefix "++ ")
function(gamagos_message message)
    set(processedMessage "")
    string(CONCAT processedMessage ${CustomMessagePrefix} ${message})
    message(${processedMessage})
endfunction(gamagos_message)

# =======================================
# Other useful custom variables
# =======================================

set(InfoTag "[INFO] ")
set(DebugTag "[DEBUG] ")
set(WarningTag "[WARNING] ")
set(ErrorTag "[ERROR] ")

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Setup and Configuration Code
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

project(
    gamagos_CLI_MarkdownSorter
    VERSION 0.0.0.0 
    DESCRIPTION "A simple markdown sorter that works in via cli to sort markdown files while preserving logical grouping e.g. keeping sub-headings under their respective headings"
    LANGUAGES C
)
cmake_minimum_required(VERSION 4.0)
set(CMAKE_C_STANDARD 23)

# ===================================================
# Set compilation and linking options for GCC, Clang
# and MSVC depending on compiler and build type
# ===================================================

if (CMAKE_C_COMPILER_ID MATCHES "GCC|Clang")
	# -------------------------------
	# Common options
	# -------------------------------
	add_compile_options(-Wall)
	add_link_options(-Wall)

	# -------------------------------
	# Options for Debug mode
	# -------------------------------
	if (CMAKE_BUILD_TYPE MATCHES "Debug")
		gamagos_message("${InfoTag}BUILDING DEBUG MODE")
		# Address sanitization for easier debugging of memory bugs
		add_compile_options(-g -fno-omit-frame-pointer -fno-optimize-sibling-calls -fsanitize=address)
		add_link_options(-g -fno-omit-frame-pointer -fno-optimize-sibling-calls -fsanitize=address)
	endif()

	# -------------------------------
	# Options for Release mode
	# -------------------------------
	if (CMAKE_BUILD_TYPE MATCHES "Release")
		gamagos_message("${InfoTag}BUILDING Release MODE")
		add_compile_options(-O3 -static)
		add_link_options(-O3 -static)
	endif()
elseif(CMAKE_C_COMPILER_ID MATCHES "MSVC")
	# -------------------------------
	# Options for Debug mode
	# -------------------------------
	if (CMAKE_BUILD_TYPE MATCHES "Debug") 
		add_compile_options(/fsanitize=address /fsanitize=kernel-address /fsanitize=fuzzer /fsanitize-address-use-after-return)
		add_link_options(/Debug:FULL /INCREMENTAL:NO) # Add debug symbols to the binaries and disable incremental linking, as it is incompatible with the msvc address sanitizer
		# Add the clang address sanitizer dll file to the build dir, because msvc does not automatically include that address sanitizer dll file, that is required for address sanitization with msvc
		set(CLANG_DLL_DIR "/CLI-mdSorter/Libraries/CLang-ASAN/")
		set(CLANG_DLL_DIR_IN_BUILD_DIR "${CMAKE_BINARY_DIR}/Main/Source/${CMAKE_BUILD_TYPE}")
		add_custom_target(clang_ASAN_dll
			COMMAND
				"${CMAKE_COMMAND}" -E copy_directory "${CLANG_DLL_DIR}" "${CLANG_DLL_DIR_IN_BUILD_DIR}"
		)
		add_dependencies(GalaxyCollision clang_ASAN_dll)
	endif() #TODO add more debug and warning flags if building for debug
	
	# -------------------------------
	# Options for Release mode
	# -------------------------------
	if (CMAKE_BUILD_TYPE MATCHES "Release")
		set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded") # This makes msvc build static libraries
	endif()
else()
	gamagos_message("${WarningTag}Unknown compiler. Flags could not be applied, this may cause errors") #TODO make variable for tags
endif()

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Main Code to make things build
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

add_subdirectory("Source")

# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
#
# Main Code for tests
#
# +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

enable_testing()
