Для создания переносимых приложений используем [Nuitka](https://nuitka.net/) (сборка в директорию).

Необходимо использовать её на той системе, для которой формируется пакет (например, 32-битный Windows&nbsp;7).

```
pip install Pillow
pip install nuitka
nuitka --standalone catframes.py
nuitka --standalone --windows-console-mode=disable --enable-plugin=tk-inter catmanager.py
```

При первом запуске Nuitka предложит скачать компилятор и анализатор зависимостей. Если ответить оба раза `yes`, всё соберётся автоматически.
Затем папки `catframes.dist` и `catmanager.dist` нужно слить воедино.

_____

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

_____

А на 64-битных системах наоборот [PyInstaller](https://pyinstaller.org/) делает сборки, на которые меньше агрятся антивирусы.
Во всяком случае, пока. Эти два пакета взаимозаменяемы.

```
pip install Pillow
pip install pyinstaller
pyinstaller catframes.py
pyinstaller -w catmanager.py
```

_____

Чтобы создать установщик, должен быть установлен Inno Setup версии 6.1.0 или выше.

Также в Inno Setup необходимо установить [китайский язык](https://github.com/kira-96/Inno-Setup-Chinese-Simplified-Translation) в папку `Languages`.

После компиляции, берётся папка `installer` (или её содержимое, разве что без файла `test.pas`), и собранное приложение помещается в подпапку `build`.
Затем нужно открыть и запустить сборку `catframes.iss`.
