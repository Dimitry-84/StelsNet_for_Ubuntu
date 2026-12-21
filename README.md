# StelsNet for Ubuntu
StelsNet network tunneling client for Ubuntu OS
##  Установка на Ubuntu / Debian (x64)

### Системные требования
* **ОС:** Ubuntu 20.04 / 22.04 / 24.04 LTS (или другой дистрибутив на базе Debian)
* **Архитектура:** 64-bit (`amd64` / `x86_64`)

### Быстрая установка через терминал
1. Скачайте `.deb`-пакет из раздела **Assets** ниже (или сразу через терминал):
   ```bash
   wget https://github.com/Dimitry-84/StelsNet/releases/download/Ubuntu-24.04-v1.0.3/StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
   ```
2. Установите пакет вместе со всеми необходимыми зависимостями:
   ```bash
   sudo apt update
   sudo apt install ./StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
   ```
3. Запустите **StelsNet** из меню приложений или из терминала.

### Если при установке возникли проблемы
* Если `apt install` сообщает об ошибке доступа к файлу из папки `/root` или `/tmp`, переместите пакет в домашнюю директорию (`~/`) и повторите команду, либо установите через `dpkg`:
  ```bash
  sudo dpkg -i StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
  sudo apt-get install -f
  ```
* Для работы TUN-режима (системного туннелирования всего трафика) клиент может запросить права администратора (`sudo`).

### Удаление программы
```bash
sudo apt remove stelsnet-client
```
##  Installation on Ubuntu / Debian (x64)

### System Requirements
* **OS:** Ubuntu 20.04 / 22.04 / 24.04 LTS (or another Debian-based distribution)
* **Architecture:** 64-bit (`amd64` / `x86_64`)

### Quick Installation via Terminal
1. Download the `.deb` package from the **Assets** section below (or directly via the terminal):
   ```bash
   wget https://github.com/Dimitry-84/StelsNet/releases/download/Ubuntu-24.04-v1.0.3/StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
   ```
2. Install the package along with all required dependencies:
   ```bash
   sudo apt update
   sudo apt install ./StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
   ```
3. Launch **StelsNet** from your application menu or via the terminal.

### If you encounter issues during installation
* If `apt install` reports a file access error related to the `/root` or `/tmp` directories, move the package to your home directory (`~/`) and run the command again, or use `dpkg` to install it:
  ```bash
  sudo dpkg -i StelsNet-client-1.0.3_routing_ip_amd64-stable.deb
  sudo apt-get install -f
  ```
* To use TUN mode (system-wide traffic tunneling), the client may require administrator privileges (`sudo`).

### Uninstalling the program
```bash
sudo apt remove stelsnet-client
```
