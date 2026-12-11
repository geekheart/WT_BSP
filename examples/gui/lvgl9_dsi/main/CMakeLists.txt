idf_component_register(SRCS "lvgl9_dsi.c" PRIV_REQUIRES wt_bsp log freertos esp_lcd esp_driver_gpio esp_driver_i2c)

# 6.1.0 enables a P4 L1D cache mode that can livelock during dual-core startup.
if(CONFIG_IDF_TARGET_ESP32P4 AND CONFIG_WT_BSP_BOARD_WT9932P4C61_TINY
   AND CONFIG_ESP32P4_REV_MIN_FULL GREATER_EQUAL 300 AND NOT CONFIG_ESP_SYSTEM_SINGLE_CORE_MODE
   AND IDF_VERSION_MAJOR EQUAL 6 AND IDF_VERSION_MINOR EQUAL 1 AND IDF_VERSION_PATCH EQUAL 0)
    target_compile_definitions(${COMPONENT_LIB} PRIVATE LVGL9_P4C61_CACHE_WORKAROUND=1)
    target_link_options(${COMPONENT_LIB} INTERFACE "LINKER:--wrap=cache_hal_init")
endif()
