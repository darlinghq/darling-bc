project(bc)

cmake_minimum_required(VERSION 3.13)

# Automatically escape macros
cmake_policy(SET CMP0005 NEW)

include(darling_exe)
include(InstallSymlink)

add_definitions(
	# the flags Apple's Xcode project builds bc with, minus BC_ENABLE_EDITLINE:
	# that one needs <editline/readline.h>, which this SDK does not provide, and
	# without it bc's own history stub is used (bc/include/file.h)
	-DBUILD_TYPE=A
	-DMAINEXEC=bc
	-DNDEBUG
	-DBC_ENABLE_HISTORY
	-DBC_ENABLE_EXTRA_MATH
	-DBC_ENABLED
	-DDC_ENABLED
)

# Hide warnings
add_definitions(
	-Wno-pointer-sign
	-Wno-implicit-function-declaration
)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -nostdinc -fwrapv -fPIC -funsigned-char")

include_directories(
	${CMAKE_CURRENT_SOURCE_DIR}/bc/include
)

# bc 1.07.1 embeds its libraries (lib.bc, lib2.bc) and its help texts as string
# literals; Apple's xcodescripts/generate_sources.sh runs bc/gen/strgen.sh for each.
set(bc_generated
	${CMAKE_CURRENT_BINARY_DIR}/lib.c
	${CMAKE_CURRENT_BINARY_DIR}/lib2.c
	${CMAKE_CURRENT_BINARY_DIR}/bc_help.c
	${CMAKE_CURRENT_BINARY_DIR}/dc_help.c
)

add_custom_command(
	OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/lib.c
	COMMAND sh gen/strgen.sh gen/lib.bc ${CMAKE_CURRENT_BINARY_DIR}/lib.c 0 bc_lib bc_lib_name 1 1
	DEPENDS bc/gen/lib.bc bc/gen/strgen.sh
	WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bc
	COMMENT "Generating lib.c"
	VERBATIM
)

add_custom_command(
	OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/lib2.c
	COMMAND sh gen/strgen.sh gen/lib2.bc ${CMAKE_CURRENT_BINARY_DIR}/lib2.c 0 bc_lib2 bc_lib2_name 1 1
	DEPENDS bc/gen/lib2.bc bc/gen/strgen.sh
	WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bc
	COMMENT "Generating lib2.c"
	VERBATIM
)

add_custom_command(
	OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/bc_help.c
	COMMAND sh gen/strgen.sh gen/bc_help.txt ${CMAKE_CURRENT_BINARY_DIR}/bc_help.c 0 bc_help
	DEPENDS bc/gen/bc_help.txt bc/gen/strgen.sh
	WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bc
	COMMENT "Generating bc_help.c"
	VERBATIM
)

add_custom_command(
	OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/dc_help.c
	COMMAND sh gen/strgen.sh gen/dc_help.txt ${CMAKE_CURRENT_BINARY_DIR}/dc_help.c 0 dc_help
	DEPENDS bc/gen/dc_help.txt bc/gen/strgen.sh
	WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bc
	COMMENT "Generating dc_help.c"
	VERBATIM
)

set(bc_sources
	bc/src/args.c
	bc/src/bc.c
	bc/src/bc_lex.c
	bc/src/bc_parse.c
	bc/src/data.c
	bc/src/dc.c
	bc/src/dc_lex.c
	bc/src/dc_parse.c
	bc/src/file.c
	bc/src/history.c
	bc/src/lang.c
	bc/src/lex.c
	bc/src/library.c
	bc/src/main.c
	bc/src/num.c
	bc/src/opt.c
	bc/src/parse.c
	bc/src/program.c
	bc/src/rand.c
	bc/src/read.c
	bc/src/vector.c
	bc/src/vm.c
)

add_darling_executable(bc ${bc_sources} ${bc_generated})

install(TARGETS bc DESTINATION libexec/darling/usr/bin)

# bc decides whether it is bc or dc from argv[0]; Apple links dc to the bc binary
# (xcodescripts/bc_link.sh).
InstallSymlink(bc libexec/darling/usr/bin/dc)

install(FILES bc/manuals/bc/N.1 RENAME bc.1 DESTINATION libexec/darling/usr/share/man/man1)
install(FILES bc/manuals/dc/N.1 RENAME dc.1 DESTINATION libexec/darling/usr/share/man/man1)
