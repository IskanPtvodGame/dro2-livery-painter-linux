# Running DRO2 Livery Painter on Linux (CachyOS / Arch / SteamOS)

[English](#english) | [Русский](#русский)

---

## English

Since **DRO2 Livery Painter** is written in Python (`PySide6` + `PyTorch`), attempting to convert your image under Wine/Proton will result in an error like this:
`OSError: [WinError 126] The specified module could not be found. Error loading ...\torch\lib\shm.dll`.

Instead of fighting Windows libraries in Proton, you can unpack the app once via the installer and then run it directly on native Linux—this way, it launches instantly and takes full advantage of your NVIDIA GPU (CUDA).

### Step 1. Unpack files from the installer
1. Download the official `.exe` installer for *DRO2 Livery Painter* ([DRO2 Livery Painter](https://github.com/CarXTechnologies/DRO2-livery-painter))
2. Run it via **Steam** (as a non-Steam game with Proton) or **Faugus Launcher**.
3. Complete the installation (leave the installation path inside the prefix at its default) and close the app window.

### Step 2. Move the app to your home directory
Open a terminal and copy the program files from the prefix to `~/DRO2_Livery_Painter`, removing the bundled Windows Python:

* **If installed via Faugus Launcher** *(replace `PREFIX_NAME` with your entry name, e.g., `default`)*:
  ```bash
  mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/Faugus/PREFIX_NAME/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

* **If installed via Steam**:
  ```bash
  mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/.local/share/Steam/steamapps/compatdata/*/pfx/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

*(After moving the files, you can delete the prefix and remove the entry from Steam/Faugus).*

### Step 3. Set up a native Python environment
Create an isolated virtual environment (`venv`) and install the dependencies (PyTorch with NVIDIA CUDA support will be installed automatically):

```bash
python -m venv ~/dro2_venv && \
~/dro2_venv/bin/pip install torch torchvision pillow numpy PySide6 scipy
```

### Step 4. Create an application menu shortcut
Run the block below (via `bash` so it works in any shell, including `fish` and `zsh`):

```bash
bash -c '
mkdir -p ~/.local/share/applications
ICON_PATH=\$(find ~/DRO2_Livery_Painter/assets -maxdepth 2 -type f  -iname "*.png" -o -iname "*.svg" -o -iname "*.ico"  | head -n 1)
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

**DRO2 Livery Painter** will now appear in your application menu.

### Verifying GPU Support (NVIDIA CUDA)
During unpacking via Wine/Proton, the installer might complain about "outdated drivers"—this is normal due to emulation. To verify that your GPU is properly detected on native Linux, run:

```bash
~/dro2_venv/bin/python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not found')"
```

---

## Русский

Поскольку **DRO2 Livery Painter** написан на Python (`PySide6` + `PyTorch`), при попытке конвертировать ваше изображение программа выдаст ошибку по типу этой:
`OSError: [WinError 126] Модуль не найден. Error loading ...\torch\lib\shm.dll`.

Чтобы не бороться с Windows-библиотеками в Proton, программу можно один раз распаковать через установщик, а затем запускать напрямую в нативном Linux - так она работает мгновенно и полноценно использует видеокарту NVIDIA (CUDA).

### Шаг 1. Распаковка файлов из установщика
1. Скачайте официальный `.exe` установщик *DRO2 Livery Painter* ([DRO2 Livery Painter](https://github.com/CarXTechnologies/DRO2-livery-painter))
2. Запустите его через **Steam** (как стороннюю игру с Proton) или **Faugus Launcher**.
3. Пройдите установку до конца (путь внутри префикса оставьте по умолчанию) и закройте окно программы.

### Шаг 2. Перенос программы в домашнюю папку
Откройте терминал и перенесите файлы программы из префикса в `~/DRO2_Livery_Painter`, удалив ненужный Windows-Python:

* **Если ставили через Faugus Launcher** *(замените `ИМЯ_ПРЕФИКСА` на имя вашей записи, например `default`)*:
  ```bash
  mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/Faugus/ИМЯ_ПРЕФИКСА/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

* **Если ставили через Steam**:
  ```bash
  mkdir -p ~/DRO2_Livery_Painter && \
  cp -r ~/.local/share/Steam/steamapps/compatdata/*/pfx/drive_c/users/steamuser/AppData/Local/Programs/"DRO2 Livery Painter"/* ~/DRO2_Livery_Painter/ && \
  rm -rf ~/DRO2_Livery_Painter/python ~/DRO2_Livery_Painter/unins000.*
  ```

*(После переноса сам префикс и запись в Steam/Faugus можно удалить).*

### Шаг 3. Установка нативного окружения Python
Создайте изолированное виртуальное окружение `venv` и установите зависимости (PyTorch с поддержкой NVIDIA CUDA подтянется автоматически):

```bash
python -m venv ~/dro2_venv && \
~/dro2_venv/bin/pip install torch torchvision pillow numpy PySide6 scipy
```

### Шаг 4. Создание ярлыка в меню приложений
Выполните блок ниже (через `bash`, чтобы сработало в любой оболочке, включая `fish` и `zsh`):

```bash
bash -c '
mkdir -p ~/.local/share/applications
ICON_PATH=\$(find ~/DRO2_Livery_Painter/assets -maxdepth 2 -type f  -iname "*.png" -o -iname "*.svg" -o -iname "*.ico"  | head -n 1)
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

### Проверка работы видеокарты (NVIDIA CUDA)
При распаковке через Wine/Proton установщик может жаловаться на «устаревшие драйверы» — это особенность эмуляции. Чтобы убедиться, что в нативном Linux видеокарта подхватилась корректно, выполните:

```bash
~/dro2_venv/bin/python -c "import torch; print('CUDA доступна:', torch.cuda.is_available()); print('Видеокарта:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Не найдена')"
```
