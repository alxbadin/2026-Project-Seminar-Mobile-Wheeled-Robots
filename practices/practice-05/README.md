Запуск в контейнере курса с ROS 2 Jazzy и Webots. Из терминала контейнера сначала собираю пакет.

```zsh
cd ~/practices_ws
colcon build --symlink-install --packages-select practice05_slam
source install/setup.zsh
cd ~/practices_ws/src/practice-05
mkdir -p bags
```

Каждая команда запускает отдельный прогон. Робот стартует в одной позе, карта SLAM строится с нуля. После начала записи робот едет вокруг цифр. Останавливаю запуск через Ctrl+C после четвёртого круга и после появления свежей карты. В командах ниже папки для повторных записей имеют суффикс `_repeat`, чтобы их можно было запустить рядом с уже записанными бэгами.

```zsh
ros2 launch practice05_slam spawn_robot.launch.py world_file:=digits_01.wbt \
  bag_path:="$PWD/bags/noise0_repeat"

ros2 launch practice05_slam spawn_robot.launch.py world_file:="digits_01 EN 002.wbt" \
  bag_path:="$PWD/bags/noise002_repeat"

ros2 launch practice05_slam spawn_robot.launch.py world_file:="digits_01 EN 01.wbt" \
  bag_path:="$PWD/bags/noise01_repeat"

ros2 launch practice05_slam spawn_robot.launch.py world_file:=digits_01.wbt \
  bag_path:="$PWD/bags/tuned_noise0_repeat" \
  slam_params_file:="$PWD/config/slam_toolbox_params_recorded.yaml"
```

В первых трёх запусках стандартные параметры из примера курса. Меняется только шум энкодеров. Значения по порядку 0, 0.02 и 0.1 рад. Разрешение карты 0.05 м. В четвёртом шум снова 0, порог `minimum_travel_distance` уменьшен с 0.5 до 0.2 м и выключен `do_loop_closing`. Конфиг с этими значениями сохранён отдельно по состоянию перед записью. `slam_toolbox_params_changed.yaml` в рабочей копии менялся позже.

Записываются `/clock` для времени симуляции, `/cmd_vel` для начала движения, `/tf` для истинной позы, одометрии и поправки SLAM, `/tf_static` для привязки фреймов, `/map` для построенных карт. Эталон `maps/digits_01.yaml` и `maps/digits_01.pgm` читается в ноутбуке.

Ноутбук можно запустить на хосте. Нужен Python 3.11 или новее с Jupyter, rosbags, Matplotlib, NumPy, Pillow и PyYAML. Из папки practice-05:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install jupyter rosbags==0.11.0 matplotlib numpy pillow pyyaml
python -m jupyter notebook analysis/slam_analysis.ipynb
```

В ноутбуке выполнить все ячейки. Он читает `bags/noise0`, `bags/noise002`, `bags/noise01` и `bags/tuned_noise0` в формате MCAP. Для анализа новых записей можно поменять имена в списке `runs`.
