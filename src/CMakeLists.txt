#
#  Copyright (c) 2019, The OpenThread Authors.
#  All rights reserved.
#
#  Redistribution and use in source and binary forms, with or without
#  modification, are permitted provided that the following conditions are met:
#  1. Redistributions of source code must retain the above copyright
#     notice, this list of conditions and the following disclaimer.
#  2. Redistributions in binary form must reproduce the above copyright
#     notice, this list of conditions and the following disclaimer in the
#     documentation and/or other materials provided with the distribution.
#  3. Neither the name of the copyright holder nor the
#     names of its contributors may be used to endorse or promote products
#     derived from this software without specific prior written permission.
#
#  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
#  AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
#  IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
#  ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
#  LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
#  CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
#  SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
#  INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
#  CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
#  ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
#  POSSIBILITY OF SUCH DAMAGE.
#

add_library(openthread-b91
    alarm.c
    diag.c
    entropy.c
    flash_wrap.c
    misc.c
    radio.c
    system.c
    logging.c
    uart_wrap.c
    $<TARGET_OBJECTS:openthread-platform-utils>
)

set_target_properties(
    openthread-b91
    PROPERTIES
        C_STANDARD 99
        CXX_STANDARD 11
)

target_link_libraries(openthread-b91
    PRIVATE
        b91-drivers
        ot-config
    PUBLIC
        -L${PROJECT_SOURCE_DIR}/third_party/telink/b91/lib
        -T${PROJECT_SOURCE_DIR}/src/b91-xip.ld
		-nostartfiles
        -Wl,--gc-sections -Wl,-Map=$<TARGET_PROPERTY:NAME>.map
)

target_compile_definitions(openthread-b91
    PUBLIC
        ${OT_PLATFORM_DEFINES}
)

target_compile_options(openthread-b91 PRIVATE
    ${OT_CFLAGS}
)

target_include_directories(openthread-b91 PRIVATE
    ${OT_PUBLIC_INCLUDES}
    ${PROJECT_SOURCE_DIR}/openthread/examples/platforms
    ${PROJECT_SOURCE_DIR}/third_party/telink/b91/bootstrap
    ${PROJECT_SOURCE_DIR}/third_party/telink/b91/common
    ${PROJECT_SOURCE_DIR}/third_party/telink/b91/drivers
    ${PROJECT_SOURCE_DIR}/third_party/telink/b91/drivers/reg_include
)
