Reproducible Experiment Platform(REP) - это набор инструментов для машинного обучения и анализа данных. Во время Data Night мы предоставляем (кластер)[about:blank], где вы можете пользоваться REP, войдя с помощью своего Github-аккаунта. Также вы можете запустить REP на своём компьютере по следующей инструкции:

1. Установите docker:
 * В Windows и OS X это можно сделать с помощью [Kitematic](https://kitematic.com).
 * Для Linux есть множество инструкций. Пример: [Ubuntu](https://docs.docker.com/installation/ubuntulinux/)

2. Запустите контейнер `yandex/rep-datanight:1509.1` с открытым 8888 портом и примонтированным volume `/work`:
 * Видео-инструкция для Kitematic: https://www.youtube.com/watch?v=I1Z5bsLdt6E&feature=youtu.be
 * Или в терминах командной строки:
```
export DATA_DIR=$HOME/datanight
mkdir $DATA_DIR
docker run -d -p 8888:8888 -v $DATA_DIR:/work yandex/rep-datanight:1509.1
```
