# Running DRO2 Livery Painter on Linux (CachyOS / Arch / SteamOS)

English | Русский

## English

Starting from version **1.1.0**, **DRO2 Livery Painter** replaced PyTorch/GPU rendering with a multi-threaded C# CPU engine (`LiveryEngine.exe`) paired with a Python GUI (`PySide6`). 

Because the Python UI runs natively on Linux while the rendering engine is a Windows executable (`LiveryEngine.exe`), running the app directly without patching will trigger a `"The generator's engine doesn't start"` error. Below is how to run the UI natively on Linux while seamlessly bridging `LiveryEngine.exe` through `wine`.

### Prerequisites
Make sure `python` and `wine` are installed on your system (e.g., `sudo pacman -S python wine` on Arch/CachyOS).

### Step 1. Unpack the application files
1. Download the latest `DRO2LiveryPainter-Setup-<version>.exe` from [CarXTechnologies/DRO2-livery-painter](https://github.com/CarXTechnologies/DRO2-livery-painter/releases).
2. Run the installer once via **Steam** (Proton), **Faugus Launcher**, or `wine` to extract the files (keep the default install path).
3. Close the program once installation finishes.

### Step 2. Move the files to your home folder
Open a terminal, clean any previous installation in `~/DRO2_Livery_Painter`, copy the unpacked files, and remove the bundled Windows Python runtime:

* **If installed via Faugus Launcher** *(replace `PREFIX_NAME` with your prefix folder, e.g. `default`)*:
  ```bash
  rm -rf ~/DRO2_Livery_Painter && mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/Faugus/PREFIX_NAME/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

* **If installed via Steam**:
  ```bash
  rm -rf ~/DRO2_Livery_Painter && mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/.local/share/Steam/steamapps/compatdata/*/pfx/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

### Step 3. Set up the native Python environment
Create a lightweight `venv` and install the required packages (PyTorch is no longer needed as of v1.1):

```bash
python -m venv ~/dro2_venv && \
~/dro2_venv/bin/pip install numpy pillow PySide6_Essentials
```

### Step 4. Patch `cpu_engine.py` to run `LiveryEngine.exe` via Wine
Run this snippet so the native Linux GUI launches `LiveryEngine.exe` through `wine` instead of failing on the `os.name != "nt"` check:

```bash
~/dro2_venv/bin/python -c '
from pathlib import Path
p = Path.home() / "DRO2_Livery_Painter/cpu_engine.py"
s = p.read_text(encoding="utf-8")
s = s.replace("if EXE is None or os.name != \"nt\":", "if EXE is None:")
s = s.replace("subprocess.run([str(EXE)], capture_output=True, text=True, timeout=20,\n                              creationflags=subprocess.CREATE_NO_WINDOW)", "subprocess.run([\"wine\", str(EXE)], capture_output=True, text=True, timeout=20)")
s = s.replace("flags = subprocess.CREATE_NO_WINDOW | subprocess.BELOW_NORMAL_PRIORITY_CLASS\n        p = subprocess.Popen([str(EXE), src, dst, *live], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, creationflags=flags)", "p = subprocess.Popen([\"wine\", str(EXE), src, dst, *live], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)")
p.write_text(s, encoding="utf-8")
print("Patched cpu_engine.py successfully!")
'
```

### Step 5. Create an application menu shortcut
Run the block below (wrapped in `bash -c` so it works identically in `bash`, `zsh`, and `fish`):

```bash
bash -c '
mkdir -p ~/.local/share/applications
ICON_PATH=(find "HOME/DRO2_Livery_Painter/assets" -maxdepth 2 -type f  -iname "*.png" -o -iname "*.svg" -o -iname "*.ico"  | head -n 1)
cat <<EOF > ~/.local/share/applications/dro2-livery-painter.desktop
[Desktop Entry]
Type=Application
Name=DRO2 Livery Painter
Comment=Livery generator for CarX Drift Racing Online 2
Exec=\(HOME/dro2_venv/bin/python\)HOME/DRO2_Livery_Painter/livery_app.py
Path=\$HOME/DRO2_Livery_Painter
Icon=\${ICON_PATH:-applications-graphics}
Terminal=false
Categories=Graphics;Utility;
EOF
update-desktop-database ~/.local/share/applications/ 2>/dev/null || true
'
```

---

## Русский

Начиная с версии **1.1.0**, разработчики **DRO2 Livery Painter** полностью отказались от PyTorch и видеокарты в пользу многопоточного движка на C# (`LiveryEngine.exe`), оставив интерфейс на Python (`PySide6`).

Поскольку оболочка запускается в нативном Linux, а сам движок генерации остался Windows-файлом (`LiveryEngine.exe`), без правки программа выдаст ошибку *«Движок генератора не запускается»*. Ниже — актуальная инструкция по нативному запуску интерфейса в Linux с пробросом `LiveryEngine.exe` через `wine`.

### Что понадобится
Убедитесь, что в системе установлены `python` и `wine` (для Arch / CachyOS: `sudo pacman -S python wine`).

### Шаг 1. Распаковка файлов из установщика
1. Скачайте актуальный `.exe` установщик (`DRO2LiveryPainter-Setup-<версия>.exe`) со страницы релизов [CarXTechnologies/DRO2-livery-painter](https://github.com/CarXTechnologies/DRO2-livery-painter/releases).
2. Запустите его один раз через **Steam** (с Proton), **Faugus Launcher** или обычный `wine` (путь установки внутри префикса оставьте по умолчанию).
3. Дождитесь завершения установки и закройте окно программы.

### Шаг 2. Перенос программы в домашнюю папку
Откройте терминал, очистите старую папку (если обновляетесь с прошлой версии), скопируйте новые файлы в `~/DRO2_Livery_Painter` и удалите встроенный Windows-Python:

* **Если ставили через Faugus Launcher** *(замените `ИМЯ_ПРЕФИКСА` на имя вашей записи, например `default`)*:
  ```bash
  rm -rf ~/DRO2_Livery_Painter && mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/Faugus/ИМЯ_ПРЕФИКСА/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

* **Если ставили через Steam**:
  ```bash
  rm -rf ~/DRO2_Livery_Painter && mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/.local/share/Steam/steamapps/compatdata/*/pfx/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

*(После переноса префикс и запись в Steam/Faugus можно удалить).*

### Шаг 3. Установка нативного окружения Python
Создайте виртуальное окружение `venv` и установите зависимости (тяжёлый PyTorch больше не нужен, установка займёт несколько секунд):

```bash
python -m venv ~/dro2_venv && \
~/dro2_venv/bin/pip install numpy pillow PySide6_Essentials
```

### Шаг 4. Патч `cpu_engine.py` для запуска движка через Wine
Выполните команду ниже — она научит нативный интерфейс запускать `LiveryEngine.exe` через `wine` и уберёт проверку `os.name != "nt"`:

```bash
~/dro2_venv/bin/python -c '
from pathlib import Path
p = Path.home() / "DRO2_Livery_Painter/cpu_engine.py"
s = p.read_text(encoding="utf-8")
s = s.replace("if EXE is None or os.name != \"nt\":", "if EXE is None:")
s = s.replace("subprocess.run([str(EXE)], capture_output=True, text=True, timeout=20,\n                              creationflags=subprocess.CREATE_NO_WINDOW)", "subprocess.run([\"wine\", str(EXE)], capture_output=True, text=True, timeout=20)")
s = s.replace("flags = subprocess.CREATE_NO_WINDOW | subprocess.BELOW_NORMAL_PRIORITY_CLASS\n        p = subprocess.Popen([str(EXE), src, dst, *live], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, creationflags=flags)", "p = subprocess.Popen([\"wine\", str(EXE), src, dst, *live], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)")
p.write_text(s, encoding="utf-8")
print("Patched cpu_engine.py successfully!")
'
```

### Шаг 5. Создание ярлыка в меню приложений
Выполните блок ниже (через `bash -c`, чтобы команда корректно отработала в `bash`, `zsh` и `fish`):

```bash
bash -c '
mkdir -p ~/.local/share/applications
ICON_PATH=(find "HOME/DRO2_Livery_Painter/assets" -maxdepth 2 -type f  -iname "*.png" -o -iname "*.svg" -o -iname "*.ico"  | head -n 1)
cat <<EOF > ~/.local/share/applications/dro2-livery-painter.desktop
[Desktop Entry]
Type=Application
Name=DRO2 Livery Painter
Comment=Генератор ливрей для CarX Drift Racing Online 2
Exec=\(HOME/dro2_venv/bin/python\)HOME/DRO2_Livery_Painter/livery_app.py
Path=\$HOME/DRO2_Livery_Painter
Icon=\${ICON_PATH:-applications-graphics}
Terminal=false
Categories=Graphics;Utility;
EOF
update-desktop-database ~/.local/share/applications/ 2>/dev/null || true
'
```

После этого **DRO2 Livery Painter** появится в меню приложений.
