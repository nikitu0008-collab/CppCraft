# CppCraft

Визуальный генератор C++-кода на FLTK. Приложение позволяет собирать базовый каркас программы из готовых блоков (библиотеки, переменные, циклы, условия, массивы, функции, vector, fstream, class/struct) и сохранять результат в `.cpp` файл.

## Возможности

- Графический интерфейс на FLTK (desktop).
- Добавление STL-библиотек из списка.
- Генерация блоков:
  - переменные (`int`, `double`, `float`, `std::string`, `bool`, `auto`);
  - циклы (`for`, `while`, `do-while`);
  - `switch/case`, `if`, `else if`;
  - одномерные/двумерные/динамические массивы;
  - функции;
  - `std::vector`;
  - `fstream` / `ifstream` / `ofstream`;
  - `class` / `struct`.
- Предпросмотр сгенерированного кода в окне.
- Сохранение результата в `.cpp` файл.

## Требования

- C++ компилятор с поддержкой C++23 (используется `<print>` / `std::println`)
  - GCC 14+ / Clang 18+ / MSVC с поддержкой C++23
- CMake 3.20+
- FLTK 1.3+ (dev-пакет)

### Установка FLTK

**Ubuntu/Debian**
```bash
sudo apt update
sudo apt install -y g++ cmake libfltk1.3-dev
```

**Fedora**
```bash
sudo dnf install -y gcc-c++ cmake fltk-devel
```

**macOS (Homebrew)**
```bash
brew install cmake fltk
```

**Windows (vcpkg, пример)**
```powershell
vcpkg install fltk
```
При сборке через vcpkg передайте toolchain CMake (`-DCMAKE_TOOLCHAIN_FILE=.../vcpkg.cmake`).

## Сборка

```bash
git clone https://github.com/nikitu0008-collab/CppCraft.git
cd CppCraft
cmake -S . -B build
cmake --build build
```

Запуск:

```bash
./build/cpp_craft
```

На Windows исполняемый файл будет в `build/Debug/cpp_craft.exe` или `build/cpp_craft.exe` (зависит от генератора).

## Использование

1. Запустите приложение.
2. Нажмите нужную кнопку категории (например, `Variables`, `Cycles`, `Function`).
3. Заполните параметры в диалоговом окне и нажмите `Добавить`.
4. Проверьте результат в области предпросмотра (`Preview Code`).
5. Нажмите `Save & Exit`, чтобы сохранить `.cpp` файл.

> Примечание: генератор создаёт учебный каркас кода. Сгенерированный файл обычно требует ручной доработки (логика условий, тела циклов/функций, ввод/вывод и т.д.).

## Структура проекта

```text
CppCraft/
├── include/
│   ├── CodeGenerator.hpp   # Логика генерации кода
│   ├── GuiGenerator.hpp    # GUI (FLTK)
│   └── LibraryList.hpp     # Список STL-заголовков
├── src/
│   ├── CodeGenerator.cpp
│   ├── GuiGenerator.cpp
│   └── main.cpp
├── CMakeLists.txt
└── README.md
```

## Известные ограничения

- Проект генерирует шаблонный код, а не полноценную готовую программу.
- Нет сохранения/загрузки проекта.
- Для некоторых блоков используется упрощённая генерация (например, фиксированные имена массивов/плейсхолдеры условий).
- Консольные методы в `CodeGenerator` сохранены для CLI-режима, но основной сценарий сейчас — GUI.

## Идеи для улучшения

- Добавить сохранение/загрузку проекта.
- Добавить экспорт в папку с `CMakeLists.txt`.
- Добавить подсветку синтаксиса в предпросмотре.
- Добавить шаблоны программ (CLI, калькулятор, работа с файлами).
- Добавить тесты генератора.

## Лицензия

MIT — см. [LICENSE](LICENSE).
