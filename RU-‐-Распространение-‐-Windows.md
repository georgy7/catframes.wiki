Для создания переносимых приложений используем [PyInstaller](https://pyinstaller.org/), сборка в директорию (стандартные опции).

Необходимо использовать его на той системе, для которой формируется пакет (например, 32-битный Windows&nbsp;7).

```
pip install -U pyinstaller

cd catframes\src\catframes\

pyinstaller catframes.py
```

Затем, если перенести куда-то полученную папку dist, почистить директорию, снова выполнить ту же команду для `catmanager.py` и сравнить их, окажется, что содержимое `_internal` - это набор немодифицированных модулей, который может быть слит воедино для нескольких исполняемых файлов:

![pyinstaller_experiment](https://github.com/user-attachments/assets/9127def5-1926-469d-9e6e-a03032e165f3)
