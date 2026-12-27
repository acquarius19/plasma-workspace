# SPDX-License-Identifier: BSD-2-Clause
# SPDX-FileCopyrightText: Marco Martin <notmart@gmail.com>

add_subdirectory(src)
if(BUILD_TESTING)
    add_subdirectory(tests)
endif()