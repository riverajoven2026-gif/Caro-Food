# CARO FOOD POS — Android

Este proyecto empaqueta la aplicación web CARO FOOD POS como una app Android mediante Capacitor.

## Requisitos
- Cuenta de GitHub.
- Para compilar localmente: Node.js 20+, Android Studio y Java 21.
- Para compilar en GitHub: no necesitas instalar Android Studio; se usa GitHub Actions.

## Subir a GitHub
1. Entra a https://github.com e inicia sesión.
2. Pulsa **New repository**.
3. Escribe `caro-food-pos`, selecciona **Public** o **Private** y pulsa **Create repository**.
4. En el repositorio, pulsa **Add file → Upload files**.
5. Descomprime este ZIP en tu computador.
6. Sube el contenido de la carpeta `caro_food_pos_android` (no la carpeta contenedora) al repositorio. Debes ver `www`, `package.json`, `capacitor.config.json` y `.github`.
7. Pulsa **Commit changes**.

## Generar el APK desde GitHub
1. Abre la pestaña **Actions** del repositorio.
2. Si GitHub solicita habilitar Actions, acepta.
3. Abre el flujo **Construir APK CARO FOOD POS**.
4. Pulsa **Run workflow** y confirma.
5. Espera a que termine con una marca verde.
6. Abre la ejecución completada y baja a **Artifacts**.
7. Descarga `CARO-FOOD-POS-APK`.
8. Descomprime el ZIP descargado: dentro estará `app-debug.apk`.
9. Pasa el APK al celular Android e instálalo. Android puede pedir autorización para instalar aplicaciones de esa fuente.

## Actualizar la aplicación
Cuando cambies `www/index.html`, súbelo al repositorio y confirma los cambios. El flujo de GitHub Actions generará un APK nuevo.

## Identificador
- Nombre: CARO FOOD POS
- Android application ID: `com.carofood.pos`

## Limitaciones de esta versión
El HTML original informa que los datos se guardan en el navegador/dispositivo. Este empaquetado no crea sincronización entre teléfonos ni respaldo en la nube. Antes de operar con información real, configura respaldos y una solución de base de datos compartida si varios dispositivos deben trabajar juntos.

El APK generado por el flujo es de depuración (`debug`), útil para instalar y probar. Para distribuirlo formalmente en Play Store se debe preparar una compilación de lanzamiento firmada.
