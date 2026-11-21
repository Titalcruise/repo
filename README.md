# Introduciendo titalcruise-battery-warning

- Titalcruise Battery Warning es una aplicación diseñada para mostrar avisos personalizados cuando la batería de un equipo portátil alcanza determinados niveles de carga durante la descarga.

---

# Introduciendo titalcruise-runner

- Titalcruise Runner es una terminal básica parecida al Ejecutar de Windows. Para abrirla se necesita la combinación de teclas Super (Windows) + R y escribir un direcotrio (se abre con Nautilis) o el nombre clave de una aplicación para ejecutarla.

---

# Cambios en titalcruise-graphics 1.1-2

- Se eliminaron los scripts de mantenimiento que causaban errores durante la configuración del paquete.

- Se eliminó la gestión automática de la desviación del tema de GNOME.

- Se conservó el tema personalizado de GNOME Shell y se incluyó una copia del tema original para su recuperación manual.

- Se simplificó la estructura de mantenimiento del paquete para mejorar la estabilidad de la instalación y actualización.

---

# Web

*TitalcruiseOS* cuenta actualmente con una página web adaptada para 1920x1080.

Para encontrar más información, descargas, entre otros, visita https://titalcruise.wixsite.com/titalcruise-oficial/

---

# titalcruise-* (v1.0)

Agregamos nuevos paquetes para *TitalcruiseOS*, los cuales son titalcruise-graphics, titalcruise-sounds y titalcruise-backgrounds.

Estos paquetes definirán la identidad visual de TitalcruiseOS.

---

# calamares-settings-titalcruise 1.1-3

Configuraciones personalizadas de *calamares-settings-titalcruise* para *TitalcruiseOS*.

Este paquete ajusta el instalador del sistema

---

# Características

* Agregregamos el archivo faltante grubcfg.conf al modulo /modules.

---

# base-files 14.2-1

Configuraciones personalizadas de *base-files* para *TitalcruiseOS*.

Este paquete ajusta el personalizador e identificador del sistema>

---

# Características

* Agregamos `BUILD_ID=20260709`.
* Idenfificador mediante BUILD_ID.

---
# calamares-settings-titalcruise

Configuraciones personalizadas de *Calamares Installer* para *TitalcruiseOS*.

Este paquete ajusta el instalador del sistema para ofrecer una experiencia fluida, personalizada y con soporte completo para cifrado de disco completo (LUKS).

---

# Características

* Soporte completo para LUKS2: Instalación cifrada integrada con soporte para `cryptsetup` e `initramfs`.
* Secuencia de instalación optimizada: Configuración automática de usuarios, localización, particionado y gestor de arranque (GRUB).
* Integración con Refracta Snapshot: Detecta automáticamente las imágenes ISO vivas del sistema.
* Diseño e identidad visual de TitalcruiseOS: Integración con los temas y branding de la distribución.

---
