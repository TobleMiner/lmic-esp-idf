idf_component_register(	SRCS "src/aes/ideetron/AES-128_V10.cpp" "src/aes/lmic.c"
			     "src/aes/other.c"
			     "src/hal/hal.c"
			     "src/lmic/config.h"   # header, but if .c files lo include avtundi
        "src/lmic/lmic.c"
        "src/lmic/oslmic.c"
        "src/lmic/radio.c"
    INCLUDE_DIRS "include"
        "src"
        "src/hal"
        "src/lmic"
        "src/aes"
        "src/aes/ideetron"
    REQUIRES lmic-esp-idf driver
)
