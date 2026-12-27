add_definitions(-DTRANSLATION_DOMAIN=\"kded_devicenotifications\")

kcoreaddons_add_plugin(devicenotifications SOURCES devicenotifications.cpp devicenotifications.h INSTALL_NAMESPACE "kf6/kded")

if(WITH_WAYLAND)
    qt6_generate_wayland_protocol_client_sources(devicenotifications
        FILES ${PLASMA_WAYLAND_PROTOCOLS_DIR}/kde-output-device-v2.xml PRIVATE_CODE
    )
endif()


target_compile_definitions(devicenotifications PRIVATE
    $<$<BOOL:${WITH_WAYLAND}>:PLASMA_WITH_WAYLAND>
)
target_link_libraries(devicenotifications
    $<$<BOOL:${WITH_WAYLAND}>:Qt6::WaylandClient>
    KF6::DBusAddons
    KF6::CoreAddons
    KF6::I18n
    KF6::Notifications
    UDev::UDev
    $<$<BOOL:${WITH_WAYLAND}>:$<$<BOOL:${WITH_WAYLAND}>:Wayland::Client>>
)
