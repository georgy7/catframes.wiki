Для создания переносимых приложений используем [PyInstaller](https://pyinstaller.org/), сборка в директорию (стандартные опции).

Необходимо использовать его на той системе, для которой формируется пакет (например, 32-битный Windows&nbsp;7).

```
pip install -U pyinstaller

cd catframes\src\catframes\

pyinstaller catframes.py
```

Затем, если перенести куда-то полученную папку dist, почистить директорию, снова выполнить ту же команду для `catmanager.py` (нужно использовать опцию `-w` для GUI-приложений) и сравнить их, окажется, что содержимое `_internal` - это набор немодифицированных модулей, который может быть слит воедино для нескольких исполняемых файлов:

![pyinstaller_experiment_2](https://github.com/user-attachments/assets/ece00038-c41a-41b7-a8b1-71330cc9bb0e)

Альтернативно, можно использовать [Nuitka](https://nuitka.net/). Принцип тот же — две папки сливаются воедино.

```
pip install nuitka
nuitka --standalone catframes.py
nuitka --standalone --windows-console-mode=disable --enable-plugin=tk-inter catmanager.py
```

Для тестирования, [на официальном сайте FFmpeg](https://ffmpeg.org/download.html) я нашел сборки только для 64-битных систем.

Для x86 использую это: https://archive.org/details/FFmpegWindows2020082432-bitZeranoe
| **[Зеркало](https://itustinov.ru/mirror/ffmpeg-20200824-3477feb-win32-static.zip)**

```
ffmpeg-20200824-3477feb-win32-static.zip
Размер: 69033813 байт

CRC32: 589179de
MD5: f116ec8f16a8b9dca294409036fe73e5
SHA1: ab875d90406ae0fc0ee2dba2d4b53ee6df91f9d1
SHA256: bc771b41b448ed1bc2f45d6bfc30e6ea40d2682b8f9c721e7b76c2c4c6c143ee
```

