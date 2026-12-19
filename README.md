# Запуск DRO2 Livery Painter на Linux (CachyOS / Arch / SteamOS)

Поскольку **DRO2 Livery Painter** написан на Python (`PySide6` + `PyTorch`), при попытке конвертировать ваше изображение программа выдаст ошибку по типу этой:
`OSError: [WinError 126] Модуль не найден. Error loading ...\torch\lib\shm.dll`.

Чтобы не бороться с Windows-библиотеками в Proton, программу можно один раз распаковать через установщик, а затем запускать напрямую в нативном Linux - так она работает мгновенно и полноценно использует видеокарту NVIDIA (CUDA).

---

## Шаг 1. Распаковка файлов из установщика
1. Скачайте официальный `.exe` установщик *DRO2 Livery Painter* (https://github.com/CarXTechnologies/DRO2-livery-painter)
2. Запустите его через **Steam** (как стороннюю игру с Proton) или **Faugus Launcher**.
3. Пройдите установку до конца (путь внутри префикса оставьте по умолчанию) и закройте окно программы.

---

## Шаг 2. Перенос программы в домашнюю папку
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

---

## Шаг 3. Установка нативного окружения Python
Создайте изолированное виртуальное окружение `venv` и установите зависимости (PyTorch с поддержкой NVIDIA CUDA подтянется автоматически):

```bash
python -m venv ~/dro2_venv && \
~/dro2_venv/bin/pip install torch torchvision pillow numpy PySide6 scipy
```

---

## Шаг 4. Создание ярлыка в меню приложений
Выполните блок ниже (через `bash`, чтобы сработало в любой оболочке, включая `fish` и `zsh`):

```bash
bash -c '
  mkdir -p ~/.local/share/applications
  ICON_PATH=$(find ~/DRO2_Livery_Painter/assets -maxdepth 2 -type f \( -iname "*.png" -o -iname "*.svg" -o -iname "*.ico" \) | head -n 1)
  cat <<EOF > ~/.local/share/applications/dro2-livery-painter.desktop
  [Desktop Entry]
  Type=Application
  Name=DRO2 Livery Painter
  Comment=Генератор ливрей для CarX Drift Racing Online 2
  Exec=/home/ipg/dro2_venv/bin/python /home/ipg/DRO2_Livery_Painter/livery_app.py
  Path=/home/ipg/DRO2_Livery_Painter
  Icon=${ICON_PATH:-applications-graphics}
  Terminal=false
  Categories=Graphics;Utility;
  EOF
  update-desktop-database ~/.local/share/applications/ 2>/dev/null || true
  '

```

После этого **DRO2 Livery Painter** появится в меню приложений.

---

## Проверка работы видеокарты (NVIDIA CUDA)
При распаковке через Wine/Proton установщик может жаловаться на «устаревшие драйверы» — это особенность эмуляции. Чтобы убедиться, что в нативном Linux видеокарта подхватилась корректно, выполните:

```bash
~/dro2_venv/bin/python -c "import torch; print('CUDA доступна:', torch.cuda.is_available()); print('Видеокарта:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Не найдена')"
```
