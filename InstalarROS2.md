# Instalación de ROS 2 Jazzy para Ubuntu 24.04 (Noble Numbat)

## 1. Configuración del Sistema
Abre tu terminal de Linux.
Copia y pega este bloque completo en tu terminal para configurar el idioma y preparar los repositorios oficiales:
```bash
# Configurar locale UTF-8
sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Añadir repositorio Universe y preparar herramientas de fuentes
sudo apt install -y software-properties-common
sudo add-apt-repository -y universe
sudo apt update && sudo apt install -y curl

# Descargar e instalar las llaves y repositorios de ROS 2
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```
## 2. Verificar los canales de actualización de Ubuntu

En la terminal ejecuta el siguiente comando:
```bash
grep Suites /etc/apt/sources.list.d/ubuntu.sources
```

Si aparece esta línea exacta, pasa directo al **Paso 3**:
``` bash
Suites: noble noble-updates noble-backports
```

Si **NO** aparece, abre el archivo `/etc/apt/sources.list.d/ubuntu.sources` de configuración con el editor nano. Para hacerlo, copia y pega este comando en tu terminal:
``` bash
sudo nano /etc/apt/sources.list.d/ubuntu.sources
``` 

Busca la línea con la palabra "Suites" y edítala para que quede así:
``` bash
Suites: noble noble-updates noble-backports
``` 

Para guardar los cambios presiona <kbd>Ctrl</kbd>+<kbd>O</kbd>, luego <kbd>Enter</kbd>, y para salir del editor, presiona <kbd>Ctrl</kbd>+<kbd>X</kbd>.

Luego, copia y pega el siguiente comando en tu terminal para actualizar el sistema:
``` bash
sudo apt clean && sudo apt update && sudo apt full-upgrade -y
``` 

## 3. Instalar ROS 2 y Herramientas de Desarrollo

Copia y pega este bloque en tu terminal para instalar todo el entorno de ROS 2 de forma automática:
``` bash
sudo apt update && sudo apt install -y ros-dev-tools
sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop
``` 

## 4. Probar la instalación

Vamos a comprobar que los sistemas de comunicación de ROS 2 funcionan, para ello, abre dos terminales.

En la Terminal 1 (Emisor), copia y pega el siguiente bloque:
``` bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
``` 

En la Terminal 2 (Receptor), copia y pega el siguiente bloque:
``` bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
``` 

Verás que el Talker empieza a publicar mensajes (Publishing: 'Hello World: X') y el Listener los recibe en tiempo real (I heard: [Hello World: X]). ¡Tu entorno de ROS 2 Jazzy está listo para trabajar!
