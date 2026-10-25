cmake_minimum_required(VERSION 3.30)
project(battleMETAL)

if (NOT TARGET fteqcc)
      message(SEND_ERROR "fteqcc target is missing. Cannot continue")
endif()

file(GLOB_RECURSE BATTLEMETAL_QC CONFIGURE_DEPENDS
          "${CMAKE_CURRENT_SOURCE_DIR}/*.qc"
          "${CMAKE_CURRENT_SOURCE_DIR}/*.qh"
)

set(QCC_FLAGS -Wno-mundane -Fkce -Fwasm -Fifvector -Fvectorlogic -Ffastarrays -Fno-boundchecks)

set(PROGS_DAT   "${CMAKE_CURRENT_BINARY_DIR}/progs.dat")
set(CSPROGS_DAT "${CMAKE_CURRENT_BINARY_DIR}/csprogs.dat")
set(MENU_DAT    "${CMAKE_CURRENT_BINARY_DIR}/menu.dat")

add_custom_command(
        OUTPUT "${PROGS_DAT}"
        COMMAND $<TARGET_FILE:fteqcc> ${QCC_FLAGS} -o "${PROGS_DAT}"
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
        DEPENDS fteqcc "${CMAKE_CURRENT_SOURCE_DIR}/progs.src" ${BATTLEMETAL_QC}
        COMMENT "battleMETAL SSQC -> progs.dat"
        VERBATIM
)
add_custom_command(
        OUTPUT "${CSPROGS_DAT}"
        COMMAND $<TARGET_FILE:fteqcc> ${QCC_FLAGS} -o "${CSPROGS_DAT}"
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/client"
        DEPENDS fteqcc "${CMAKE_CURRENT_SOURCE_DIR}/client/progs.src" ${BATTLEMETAL_QC}
        COMMENT "battleMETAL CSQC -> csprogs.dat"
        VERBATIM
)
add_custom_command(
        OUTPUT "${MENU_DAT}"
        COMMAND $<TARGET_FILE:fteqcc> ${QCC_FLAGS} -o "${MENU_DAT}"
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/menu"
        DEPENDS fteqcc "${CMAKE_CURRENT_SOURCE_DIR}/menu/progs.src" ${BATTLEMETAL_QC}
        COMMENT "battleMETAL menu -> menu.dat"
        VERBATIM
)
add_custom_target(battlemetal-ssqc DEPENDS "${PROGS_DAT}")
add_custom_target(battlemetal-csqc DEPENDS "${CSPROGS_DAT}")
add_custom_target(battlemetal-menu DEPENDS "${MENU_DAT}")
add_custom_target(battlemetal-qc ALL
        DEPENDS "${PROGS_DAT}" "${CSPROGS_DAT}" "${MENU_DAT}"
)