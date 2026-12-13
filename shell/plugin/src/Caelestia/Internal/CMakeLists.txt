# Upstream 2.8.0 compila todo con QT_NO_CAST_FROM_ASCII/TO_ASCII/FROM_BYTEARRAY
# (novedad del CMakeLists raíz), pero este módulo es código local anterior a ese
# cambio y usa literales ASCII. Este directorio se crea con add_subdirectory
# tras el add_compile_definitions del raíz, así que hereda una copia de las
# definiciones que se puede editar sin tocar al resto del árbol. Debe ir ANTES
# de qml_module: el target hereda las propiedades del directorio al crearse.
get_directory_property(_internal_defs COMPILE_DEFINITIONS)
if(_internal_defs)
    list(REMOVE_ITEM _internal_defs
        QT_NO_CAST_FROM_ASCII QT_NO_CAST_TO_ASCII QT_NO_CAST_FROM_BYTEARRAY)
    set_directory_properties(PROPERTIES COMPILE_DEFINITIONS "${_internal_defs}")
endif()
unset(_internal_defs)

qml_module(caelestia-internal
    URI Caelestia.Internal
    SOURCES
        circularbuffer.cpp
        circularindicatormanager.cpp
        linearindicatormanager.cpp
        hyprdevices.cpp
        hyprextras.cpp
        sparklineitem.cpp
        visualiserbars.cpp
    LIBRARIES
        Qt::Gui
        Qt::Quick
        Qt::Network
)
