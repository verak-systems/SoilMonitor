idf_component_register(SRCS "main.c"
                    PRIV_REQUIRES esp_wifi nvs_flash bt
                    INCLUDE_DIRS "."
                    REQUIRES esp_hal_ana_conv
                    REQUIRES esp_adc)
