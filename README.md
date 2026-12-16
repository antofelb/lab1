# Методы программирования 2: Множества на основе битовых полей

[![Build Status](https://travis-ci.org/UNN-ITMM-Software/mp2-lab1-set.svg)][travis]

## Новости

  - 2015-10-02
    - Создан [Gitter-чат][gitter], в котором можно задавать вопросы про выполнение лабораторных работ
  - 2015-09-25
    - Опубликованы [слайды][slides] с лекций про Git и Google Test.

## Цели и задачи

__Цель данной работы__  — разработка структуры данных для хранения множеств с
использованием битовых полей, а также освоение таких инструментов разработки
программного обеспечения, как система контроля версий [Git][git] и фрэймворк для
разработки автоматических тестов [Google Test][gtest].

Выполнение работы предполагает решение следующих задач:

  1. Реализация класса битового поля `TBitField` согласно заданному интерфейсу.
  1. Реализация класса множества `TSet` согласно заданному интерфейсу.
  1. Обеспечение работоспособности тестов и примера использования.
  1. Реализация нескольких простых тестов на базе Google Test.
  1. Публикация исходных кодов в личном репозитории на GitHub.

## Используемые инструменты

  - Система контроля версий [Git][git]
  - Фреймворк для написания автоматических тестов [Google Test][gtest]
    (подключается автоматически через CMake FetchContent)
  - Среда разработки Microsoft Visual Studio
  - Утилита [CMake](http://www.cmake.org)

## Общая структура проекта

  - `docs` — инструкции по выполнению лабораторной работы, полезные документы.
  - `include` — директория для размещения заголовочных файлов.
  - `samples` — директория для размещения демо-приложений.
  - `src` — директория с исходными кодами (cpp-файлы).
  - `test` — директория с модульными тестами и основным приложением,
    инициализирующим запуск тестов.
  - `README.md` — информация о проекте, которую вы сейчас читаете.

## Сборка и запуск (CMake)

```bash
cmake -S . -B build
cmake --build build --config Debug
# пример (Решето Эратосфена):
./build/bin/sample_prime_numbers
# тесты:
./build/bin/test_set
```

## Инструкции

  - [Инструкции по работе с Git](docs/part1-git.md)
  - [Инструкции по работе с Google Test](docs/part2-google-test.md)

<!-- LINKS -->

[git]:         https://git-scm.com/book/ru/v2
[gtest]:       https://github.com/google/googletest
[sieve]:       http://habrahabr.ru/post/91112
[travis]:      https://travis-ci.org/UNN-ITMM-Software/mp2-lab1-set
[git-guide]:   https://github.com/UNN-ITMM-Software/mp2-lab1-set/blob/master/docs/part1-git.md
[gtest-guide]: https://github.com/UNN-ITMM-Software/mp2-lab1-set/blob/master/docs/part2-google-test.md
[slides]:      https://github.com/UNN-ITMM-Software/mp2-lab1-set/tree/master/docs/slides
[upstream]:    https://github.com/UNN-ITMM-Software/mp2-lab1-set
[gitter]:      https://gitter.im/UNN-VMK-Software/mp2-lab1-set
