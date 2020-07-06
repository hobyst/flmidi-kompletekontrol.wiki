#### Summary

1. [Requisitos](#requisitos)

2. [Descargar el script](#descargar-el-script)

3. [Cambiar el identificador de dispositivo dentro del script](#cambiar-el-identificador-de-dispositivo-dentro-del-script)

4. [Asignar el script al dispositivo dentro de FL Studio](#asignar-el-script-al-dispositivo-dentro-de-fl-studio)

5. [Solución de problemas](#solución-de-problemas)

## Requisitos

- FL Studio 20.7.1 o superior
  - Lanzado el 23 de Junio de 2020
  - Versión en Windows: 20.7.1.1773
  - Versión en macOS: 20.7.1.1094
  - MIDI Scritping API versión 4
- Komplete Kontrol 2.3.0
- Maschine 2.10.1 (solo necesario para dispositivos Maschine)
- Descarga el firmware más reciente para tu dispositivo en la página de [Drivers](https://www.native-instruments.com/en/support/downloads/drivers-other-files/).
- Si hay drivers que vengan a parte para tu dispositivo (es decir, que aparte del software de Komplete Kontrol también hay que bajarse esos drivers), descarga e instala los más recientes.

## Descargar el script

Puedes ir a la página de [Lanzamientos](https://github.com/hobyst/flmidi-kompletekontrol/releases), ir al más reciente, descargar el archivo "Native-Instruments-Komplete-Kontrol.zip" y extraerlo en la carpeta de scripts de FL Studio, ubicada en:

- Windows: `Documents\Image-Line\FL Studio\Settings\Hardware\`
- macOS: `Documents/Image-Line/FL Studio/Settings/Hardware/`

Pero si quieres una instalación y actualización más automatizado, puedes usar Git y una terminal:

1. Descarga e instala [Git](https://git-scm.com/downloads)

2. Abre una terminal y ejecuta línea a línea:
   
   - Windows:
     
     ```batch
     cd "%USERPROFILE%\Documents\Image-Line\FL Studio\Settings\Hardware"
     
     git clone https://github.com/hobyst/flmidi-kompletekontrol.git --recurse-submodules "Native Instruments Komplete Kontrol"
     ```
   
   - macOS:
     
     ```bash
     cd "~/Documents/Image-Line/FL Studio/Settings/Hardware"
     
     git clone https://github.com/hobyst/flmidi-kompletekontrol.git --recurse-submodules "Native Instruments Komplete Kontrol"
     ```

Independientemente de qué método de instalación hayas usado, la estructura de carpetas y archivos dentro de la carpeta "Hardware" debería parecerse a esto:

- ...

- `Native Instruments Komplete Kontrol/`
  
  - `.git/` (esta carpeta aparecerá si has usado el método de Git)
  - `nihia/`
    - ...
    - `nihia.py`
    - ...
  - ...
  - `device_Komplete Kontrol.py`
  - `device_Komplete Kontrol (S-Series Custom MIDI Map).py`
  - ...

- ...

Si dentro de la carpeta `nihia` no hay ningún archivo llamado `nihia.py`, entonces es que has cogido el .zip equivocado de la página de lanzamientos o que ejecutaste `git clone` sin el argumento `--recurse-submodules`.

## Cambiar el identificador de dispositivo dentro del script

Como el script es capaz de soportar varios dispositivos y algunos de ellos tienen diferencias en su comportamiento, el script necesita saber qué clase de dispositivo estás usando para hacer que este actue correctamente. Sería posible hacer que FL Studio lo hiciera automáticamente, pero como a día de hoy no hay forma de obtener el nombre del dispositivo MIDI en el que el script se está ejecutando, tendrás que especificarlo de forma manual. A no ser que cambies de dispositivo o que uses distintos dispositivos de distinta serie, solo tendrás que hacerlo una vez.

Por defecto, el script está configurado para hablar con los dispositivos Komplete Kontrol S-Series MK2, Maschine MK3 y Maschine Studio. Si vas a usar uno de estos dispositivos, puedes saltarte este paso e ir al de [asignar el script](#asignar-el-script-al-dispositvo-dentro-de-fl-studio).

1. Ve a la carpeta en la que el script está ubicado

2. Abre un editor de texto (como Bloc de notas) o un editor de código (como Visual Studio Code)

3. Baja unas cuantas líneas y te encontrarás con una sección definida por un montón de almohadillas `#` y titulada "User-editable constants for script customization". Ahí, encontrarás un par de líneas que se verán como esto:
   
   ```python
   # Tells the script which kind of device are you using
   # Possible values: "A_SERIES", "M_SERIES" or "S_SERIES"
   DEVICE_SERIES = "S_SERIES"
   ```

4. La variable `DEVICE_SERIES` es la que le dice al script con qué dispositivo está interactuando . Cambia el texto de `"S_SERIES"` para que sea el identificador que coincide con tú dispositivo tal y cómo está descrito en el texto almohadillado. Si vas a usar un dispositivo que no pertenece a la familia Komplete Kontrol o tienes dudas entonces esta tabla te puede ayudar:
   
   | Dispositivo                         | `DEVICE_SERIES` ID      |
   | ----------------------------------- | ----------------------- |
   | Komplete Kontrol S MK1 (not tested) | `A_SERIES`              |
   | Komplete Kontrol S MK2              | `S_SERIES`              |
   | Komplete Kontrol M                  | `A_SERIES` o `M_SERIES` |
   | Komplete Kontrol A                  | `A_SERIES`              |
   | Maschine MK3 (not tested)           | `S_SERIES`              |
   | Maschine Studio (not tested)        | `S_SERIES`              |
   
   Otros dispositivos no se han probado ni se tiene idea de cómo se hablan con el software, pero probando cada perfil para ver cuál funciona mejor podría ser una opción.

5. Once set to the right value, just save the file and go to the next step.

Si estas usando más de un teclado y son de diferentes series, en FL Studio puedes ir a View > Script output, hacer click en la pestaña con el nombre del dispositivo que se está comportando incorrectamente (el mayor problema sería que el 4D Encoder no se comporta de la forma esperada) y modificar el valor de la variable `DEVICE_SERIES` en el momento de la ejecución ejecutando esta línea en el intérprete:

```python
DEVICE_SERIES = "<el identificador de tu dispositivo>"
```

Tendrás que hacer esto cada vez que lanzas FL Studio y solo for ese dispositivo, pero también puedes duplicar el archivo `device_Komplete Kontrol.py`, abrir la copia, cambiar el valor de la variable y cambiar el campo `# name` situado en la primera línea del script de forma que no se acaba confundiendo con el original. Después, asocia ese segundo script al dispositivo que no estaba comportandose correctamente y ya estaría resuelto.

## Asignar el script al dispositivo dentro de FL Studio

1. Conecta el teclado al ordenador

2. Lanza FL Studio

3. Ve a Options > MIDI Settings. Te encontrarás algo como esto:
   
    ![](resources/installation/script-assignment-1.png)
   
   Habrá de 2 a 3 dispositivos MIDI con el nombre de Komplete Kontrol por cada teclado conectado. En el que estamos interesados es el que tiene la etiqueta "DAW" en él. Este puerto es usado por los dispositivos de NI para enviar y recibir desde y hacia el DAW que el usuario está usando para habilitar las funciones de integración profunda.

4. Haz click en las entradas del dispositivo DAW tanto en la lista de Output como en la de Input y asígnales un puerto. Puede ser el puerto que quieras, pero tiene que ser el mismo para ambas.
   
    ![](resources/installation/script-assignment-2.gif)

5. Haz click en el botón Enable para decirle a FL Studio que reciba señales MIDI desde el teclado. Hazlo tanto en el dispositivo MIDI como en el dispositivo DAW. En los S-Series, you do it on both the lo haces tanto en el dispositivo DAW como en el que está nombrado como "Komplete Kontrol - X".
   
    ![](resources/installation/script-assignment-3.gif)

6. Finalmente, selecciona el dispositivo DAW tanto en la lista de Output como en la de Input, despliega el menú de "Controller type" y selecciona el script "Native Instruments Komplete Kontrol (user)".
   
    ![](resources/installation/script-assignment-4.gif)

Ahora, el dispositivo debería haber entrado en el modo de integración profunda, y la mesa de mezclas debería aparecer en la pantalla del dispositivo.

**Bonus para los teclados S-Series:** Debería haber un segundo script MIDI en la lista llamado "Native Instruments Komplete Kontrol (S-Series Custom MIDI Map) (user)". Puedes asociar este script al puerto MIDI de tu teclado (llamado "Komplete Kontrol - X") para usar los botones blancos que hay encima de la pantalla cuando el teclado está en modo MIDI para ejecutar diferentes acciones dentro de FL Studio (necesitas usar la plantilla MIDI predeterminada del software Komplete Kontrol para que este script opcional funcione):

| Botón | Acción                                             |
|:----- |:-------------------------------------------------- |
| 1º    | Crea un nuevo patrón y pregunta por su nombre      |
| 2º    | Muestra el playlist                                |
| 3º    | Muestra el channel rack                            |
| 4º    | Muestra el piano roll                              |
| 5º    | Muestra el selector de plugins a pantalla completa |
| 6º    | Muestra la mesa de mezclas                         |
| 7º    | Muestra los ajustes MIDI                           |
| 8º    | Cierra todas las ventanas                          |

## Solución de problemas

- **Enciende y apaga tu dispositivo:** Aunque pueda parecer simple o estúpido, encender y apagar tu dispositivo puede resolver algunos problemas en ciertas situaciones. Pruébalo primero antes de hacer nada más si tienes problemas:
  
  - **S-Series:** Estos tienen un botón de encendido dedicado en la parte de atrás. Úsalo para apagar el teclado y volver a encenderlo.
  
  - **A-Series y M-Series:** Estos solo se apagan y se encienden por la corriente USB. Para apagar y encender el teclado, simplemente desconéctalo de tu PC y vuelve a conectarlo.
  
  - Si esto no hace nada, prueba también a reiniciar tu ordenador.

- **No hay ningún puerto MIDI "DAW" (Windows):** El puerto DAW es un puerto MIDI virtual creado por el driver del teclado cuando detecta un teclado Komplete Kontrol conectado. Si no aparece, podría ser por una instalación corrupta del driver o un error de inicialización de este. Prueba a reiniciar tu PC. Si no funciona, entonces:
  
  - Desconecta cualquier dispositivo de NI de tu ordenador
  
  - Ve a la Configuración de Windows (o al Panel de Control) y desinstala todos los elementos con el nombre de Komplete Kontrol en la lista:
    
    ![](resources/installation/troubleshooting-1.png)
  
  - Reinicia tu ordenador
  
  - Ejecuta Native Access como administrador y re-instala Komplete Kontrol
  
  - Ejecuta Komplete Kontrol como administrador para finalizar la instalación de los drivers
  
  - Reinicia tu ordenador una vez más
  
  - Si el problema persiste, contacta con Native Instruments para conseguir ayuda técnica