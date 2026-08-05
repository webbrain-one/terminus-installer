

[![CircleCI](https://circleci.com/gh/alexfornuto/terminus-installer/tree/master.svg?style=svg)](https://circleci.com/gh/alexfornuto/terminus-installer/tree/master)

# Instalador de Terminus
Este es un script **no oficial de terceros** para ayudar a los nuevos usuarios a instalar [Terminus](https://github.com/pantheon-systems/terminus) en una ubicación estándar y agregar esa ubicación a `$PATH` para que pueda ejecutarse desde cualquier directorio.

## Requisitos

Dado que Terminus es solo para macOS/Linux, este script de instalación también lo es.

Antes de usar este script, debes asegurarte de tener todas las [dependencias requeridas](https://github.com/pantheon-systems/terminus#required) para Terminus.

## Uso
Este script está escrito en PHP. Usarlo es tan sencillo como descargarlo y pasarlo a `php`. El siguiente comando de una sola línea realizará ambas acciones:

```bash
curl -O https://raw.githubusercontent.com/alexfornuto/terminus-installer/master/installer.php && php installer.php
```

### Personalización
Si estás utilizando este script como parte de un proceso de distribución/instalación más amplio y deseas cambiar la ruta de instalación predeterminada (que por defecto es `/usr/local/bin`), actualiza `$installdir` con el directorio de instalación preferido. Ten en cuenta que el script **sí**:

 - Solicitará una contraseña de sudo si la ruta de instalación no se puede escribir por el usuario que ejecuta el script.
 - Intentará agregar el directorio de instalación a la variable $PATH y modificará el primer archivo de configuración de shell que encuentre para hacerlo persistente.

## Descargo de responsabilidad

Este script de instalación es un software de terceros **no oficial**. No es proporcionado, respaldado ni soportado por Pantheon Systems. Se hace disponible sin garantía ni compromiso de mantenimiento. Consulta el archivo [LICENSE](LICENSE.txt) para obtener más información.
