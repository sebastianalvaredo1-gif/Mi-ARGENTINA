# TINA DEMO (Android)

Maqueta visual educativa para Android. No es un documento oficial, no acredita identidad y no incorpora un código QR verificable.

## Compilar
Requisitos: Android Studio, JDK 17 y Android SDK Platform 35. El workflow de GitHub Actions utiliza Gradle 8.9.

1. Abrí esta carpeta desde Android Studio.
2. Esperá la sincronización de Gradle.
3. Elegí **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. El APK debug queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Uso
- La pantalla principal sigue la composición de la referencia y muestra la palabra DEMO junto a DNI Digital.
- La credencial es una superficie negra sin datos personales ni elementos de verificación.
- Deslizá horizontalmente sobre la credencial para alternar entre frontal y posterior.
- Solo el botón **Tina** abre el editor.
- El editor permite modificar el título, el texto DEMO y las imágenes frontal y posterior.
- Las imágenes se guardan localmente en IndexedDB; el texto se guarda en el almacenamiento local del dispositivo.
- La fecha y hora se actualizan usando el reloj local del teléfono al abrir o volver a la aplicación.
- Los demás controles visibles son inactivos.
