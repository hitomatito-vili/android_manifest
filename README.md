# DerpFest 17 para Xiaomi 11T Pro

Manifiesto de fuentes de la compilación personal del 10 de diciembre de 2026 para `vili`. La base y los siete proyectos modificados están fijados por SHA. La isla dinámica de esta versión pertenece a SystemUI.

## Descargar las fuentes

Desde un directorio vacío, con Android Repo instalado:

```bash
repo init -u https://github.com/hitomatito-vili/android_manifest.git -b main
repo sync -c -j4
```

## Proyectos modificados

Los siete forks publican sus cambios en la rama `vili-17`. El manifiesto selecciona las revisiones de la tabla.

| Ruta en Android | Proyecto de origen | Revisión publicada |
|---|---|---|
| `device/xiaomi/sm8350-common` | `AOSP-for-vili/android_device_xiaomi_sm8350-common` | `fba7a83233229f1703f6c76ab0012b9f636b4f15` |
| `frameworks/base` | `DerpFest-AOSP/android_frameworks_base` | `4da338d2ad3267f6e762ceb967c3a96939a87fd6` |
| `packages/apps/GameSpace` | `DerpFest-AOSP/android_packages_apps_GameSpace` | `791fe8aea0104258ce1bc921b9f31395fea64b45` |
| `packages/apps/LMOFreeform` | `DerpFest-AOSP/android_packages_apps_LMOFreeform` | `adf9eb782e03aad122c52676ae574e48be3d6e68` |
| `packages/services/DeviceAsWebcam` | `LineageOS/android_packages_services_DeviceAsWebcam` | `7e70937abebff1a599beef96956c46c561b089e1` |
| `system/update_engine` | `DerpFest-AOSP/android_system_update_engine` | `cabc6998fdc614efcdfda1041c6ec5a8829f3331` |
| `vendor/qcom/opensource/usb` | `DerpFest-AOSP/android_vendor_qcom_opensource_usb` | `7b04005d0f5b52ef412bd05c63ecdbd5152205e1` |

El commit público de `sm8350-common` parte directamente de la base del dispositivo. Su árbol Git coincide con el de la build. El cambio final afecta a dos archivos XML de audio y temperatura de CPU.

## Compilación

Con las fuentes sincronizadas y el entorno de compilación de Android preparado, ejecuta desde la raíz del árbol:

```bash
source build/envsetup.sh
lunch lineage_vili-cp2a-userdebug
m -j5 derp
```

Los siete proyectos ya incorporan los cambios personales en sus revisiones fijadas. El ZIP de referencia tiene SHA-256 `4d220cde4ed001c1ab62a687abe539fbc05b745b948b377bb6e56dc6295ca22d`.
