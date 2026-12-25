🚀 Как скачать и запустить игру


🪟 Для Windows

Если вы используете Windows, компилятор и дополнительные библиотеки устанавливать не нужно — игра уже полностью скомпилирована и готова к работе:
1. Нажмите на зелёную кнопку <> Code в верхней части страницы репозитория.
2. Выберите Download ZIP и распакуйте архив в любую удобную папку.
3. Запустите готовый .exe-файл.

🐧 Для РЕД ОС (и других Linux-систем)

Для запуска на РЕД ОС игру необходимо собрать из исходного кода. Убедитесь, что у вас установлены компилятор GCC, утилиты сборки и библиотека raylib.

Шаг 1. Установка компилятора и зависимостей

Откройте терминал и поэтапно выполните команды для установки компилятора GCC и системных библиотек, необходимых для работы графики и звука:
bash
sudo dnf install gcc make git cmake
sudo dnf install alsa-lib-devel mesa-libGL-devel libX11-devel libXrandr-devel libXi-devel libXcursor-devel libXinerama-devel
Используйте код с осторожностью.

Шаг 2. Установка библиотеки raylib

Выполните следующие команды в терминале (например, на Рабочем столе), чтобы скачать и установить библиотеку raylib в систему:
bash

 I. git clone --depth 1 https://github.com/raysan5/raylib.git

 II. cd raylib/src/
 
 III. make PLATFORM=PLATFORM_DESKTOP
 
 IV. sudo make install
 
 V. cd ../..
 
Используйте код с осторожностью.

Шаг 3. Скачивание и компиляция игры

1. Скачайте архив с игрой (зелёная кнопка <> Code → Download ZIP) и распакуйте его, либо клонируйте репозиторий. (https://github.com/pti4ka691917-boop/Parrot-adventure/releases/download/Opel/Parrot.adventure.v1.00.24.12.2026.zip)
2. Откройте терминал внутри папки с игрой (правая кнопка мыши в папке → «Открыть в терминале»).
3. Скомпилируйте проект и запустите игру:
bash
gcc main.c -o game -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
./game
Используйте код с осторожностью.

<img width="32" height="32" alt="parrot1_4" src="https://github.com/user-attachments/assets/d110dccd-0e97-4bdb-b615-16e30242b942" />
