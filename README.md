# NikonCoolscanIV-LS-40-ED

Driver and instructions to use the **Nikon Coolscan IV ED (LS-40 ED)** film scanner, connected by USB, with **Nikon Scan 4.0.3** on **Windows 10 and Windows 11 (64-bit)**.

Instrucciones en español a continuación.

---

## Qué hay en este repositorio

| Archivo | Qué es |
|---|---|
| `driver/NikonLS40.inf` | Driver para Windows de 64 bits. Asocia el escáner (USB `VID_04B0&PID_4000`) al driver genérico de escáner USB de Microsoft (`usbscan.sys`), que ya viene con Windows y está firmado. No instala ningún archivo binario. |

**El software de Nikon (Nikon Scan) no está incluido.** Es propiedad de Nikon y su licencia no permite redistribuirlo. Más abajo se explica de dónde sacarlo y cómo comprobar que es el original.

## Por qué hace falta esto

Nikon solo publicó drivers firmados para Windows 2000/XP de 32 bits. Ese driver original (`NksUSB.INF` + `nksusb.cat`) no sirve en Windows 10/11 de 64 bits:

- el `.inf` no tiene sección para 64 bits (`NTamd64`), así que Windows lo rechaza;
- su firma de Microsoft es de 2003, con MD5 y certificados caducados en 2004;
- si se edita el `.inf` para añadirle la sección de 64 bits, la firma deja de valer, porque el catálogo `.cat` guarda la huella del `.inf`.

En Windows XP, el driver de Nikon solo le decía a Windows que usara `usbscan.sys` con este escáner. Nikon Scan habla con el escáner directamente a través de ese driver. `NikonLS40.inf` hace lo mismo en 64 bits, pero **no está firmado**, así que para instalarlo hay que desactivar un momento la comprobación de firma de drivers.

## Requisitos

- Windows 10 u 11 de 64 bits en un PC con procesador **x86/x64** (Intel o AMD). No funciona en PCs con procesador ARM (Snapdragon).
- El escáner Nikon Coolscan IV ED (LS-40 ED), conectado por USB.
- Permisos de administrador.

## 1. Conseguir Nikon Scan 4.0.3

Nikon retiró la descarga en 2025. Se puede usar el CD original del escáner o la imagen del CD de Nikon Scan 4.0.3 que hay en Internet Archive:

- Página: <https://archive.org/details/nikon-scan-403>
- Archivo: `NikonScan403.iso` (313 186 304 bytes)
- MD5: `e69af7a5e935d5cdaf33b1ffbf82262f`

Para comprobar el MD5 en PowerShell:

```powershell
Get-FileHash .\NikonScan403.iso -Algorithm MD5
```

Comprobaciones hechas sobre esa imagen (diciembre de 2026):

- El driver USB de Nikon que contiene (`INF/USB`) coincide con el catálogo firmado por *Microsoft Windows Hardware Compatibility Publisher*, lo que indica que es el CD original de Nikon.
- El instalador `Nikon Scan 4.0.3/EN/Disk1/setup.exe` tiene una firma Authenticode válida de InstallShield.

## 2. Instalar Nikon Scan 4.0.3

1. Deja el escáner **apagado o desconectado**.
2. Abre la ISO con doble clic (Windows la monta como una unidad).
3. Ejecuta `Nikon Scan 4.0.3\EN\Disk1\setup.exe` y acepta las opciones por defecto. Si pregunta si debe crear la carpeta `C:\Program Files (x86)\Nikon\NkScan4`, responde **Yes**.
4. Si al final pide reiniciar, puedes decir que no: el reinicio del paso siguiente sirve para las dos cosas.

> La versión en español de Nikon Scan que venía en algunos CD es la 4.0.0. Es más antigua que la 4.0.3 y no aporta nada.

## 3. Reiniciar con la comprobación de firma desactivada

1. Enciende el escáner y conéctalo por USB.
2. Ve a **Configuración > Sistema > Recuperación > Inicio avanzado > Reiniciar ahora**.
3. Elige **Solucionar problemas > Opciones avanzadas > Configuración de inicio > Reiniciar**.
4. En la lista numerada, pulsa **7** o **F7** (*Deshabilitar el uso obligatorio de controladores firmados*).

Esta opción dura solo hasta el siguiente reinicio. Mientras está activa, no instales otros drivers ni programas.

## 4. Instalar el driver

1. Descarga este repositorio (**Code > Download ZIP**) y descomprímelo.
2. Clic derecho en Inicio > **Administrador de dispositivos**.
3. Busca el escáner. Puede aparecer como *Dispositivo desconocido*, *Nikon LS-40* o en *Otros dispositivos*, con un triángulo amarillo.
4. Clic derecho > **Actualizar controlador** > **Buscar controladores en mi equipo** > **Examinar** y elige la carpeta `driver` de este repositorio. Pulsa **Siguiente**.
5. En el aviso rojo, elige **Instalar este software de controlador de todas formas**.
6. Debe aparecer **Nikon LS-40** en **Dispositivos de imágenes**, sin triángulo amarillo.
7. Reinicia de forma **normal** (sin F7) para que la comprobación de firma vuelva a activarse. El driver ya instalado sigue funcionando.

## 5. Escanear una diapositiva

1. Con el escáner apagado, mete el adaptador de diapositivas (MA-20) en la ranura frontal. Enciende el escáner e introduce la diapositiva.
2. Abre **Nikon Scan 4** y elige el tipo de película **Positive** y **Color**.
3. Pulsa **Preview**. Si la imagen sale girada o en espejo, corrígelo con los botones de girar y voltear.
4. Ajusta el recorte y la resolución (hasta 2900 ppp). Si quieres quitar polvo y arañazos, activa **Digital ICE**. Pulsa **Scan**.
5. Guarda la imagen con **File > Save As**, en TIFF o JPEG.

## Instalación limpia de Windows y actualizaciones

- **Reinicios normales y actualizaciones mensuales:** el driver se mantiene.
- **Instalación limpia de Windows o cambio de PC:** hay que repetir los pasos 2, 3 y 4.
- **Actualización grande de Windows** (por ejemplo, de una versión 2xH2 a la siguiente): normalmente el driver se conserva. Si después el escáner vuelve a salir con triángulo amarillo, repite los pasos 3 y 4.

Consejo: guarda una copia de `NikonScan403.iso` junto con tus copias de seguridad, por si algún día desaparece de Internet Archive.

## Problemas frecuentes

- **Al instalar el driver, Windows dice que no puede comprobar la firma y no deja seguir:** no se ha arrancado con F7. Repite el paso 3.
- **Nikon Scan no encuentra el escáner:** comprueba en el Administrador de dispositivos que sale *Nikon LS-40* en *Dispositivos de imágenes*. Apaga el escáner, espera unos segundos, vuelve a encenderlo y abre Nikon Scan cuando el escáner haya terminado de iniciarse.
- **No quieres tocar drivers:** VueScan (de pago) incluye su propio driver para este escáner y funciona en Windows 11 sin estos pasos.

## Créditos y avisos

- `NikonLS40.inf` es una versión reducida, solo para el LS-40 por USB, del `scanners.inf` publicado en [colorperfect.com](https://www.colorperfect.com/XP/Vista/7/driver-for-64-Bit-Windows/Coolscan/Nikon-Scan/).
- Nikon, Coolscan y Nikon Scan son marcas de Nikon Corporation. Este proyecto no está relacionado con Nikon ni cuenta con su apoyo.
- Sin garantía: úsalo bajo tu propia responsabilidad.
- La licencia MIT de este repositorio cubre solo los archivos que contiene, no el software de Nikon.
