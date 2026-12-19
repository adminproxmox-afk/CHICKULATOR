# CHICKULATOR

Чистые программы на эзотерическом языке Chicken. Файлы `.chn` содержат только инструкции Chicken; Python здесь используется только для запуска установленного интерпретатора `chickenpy`.

## Запуск в Windows PowerShell

Установите интерпретатор (если ещё не установлен):

```powershell
py -m pip install chickenpy
```

Перейдите в папку проекта и вызовите установленную команду через полный путь. Так запуск работает, даже если папка `Scripts` не добавлена в `PATH`:

```powershell
cd "E:\app\CHICKULATOR"
$pythonExe = (py -c "import sys; print(sys.executable)").Trim()
$scriptDir = Join-Path (Split-Path $pythonExe) "Scripts"
& (Join-Path $scriptDir "chickenpy.exe") -f .\examples\add.chn
```

Другие примеры: `subtract.chn` и `multiply.chn`.

## Примеры

- `examples/add.chn` — 40 + 2
- `examples/subtract.chn` — 40 − 2
- `examples/multiply.chn` — 7 × 6

Каждая программа добавляет к результату ` chicken`.

## Ограничения языка

В стандартном Chicken есть сложение, вычитание и умножение, но нет встроенного деления, обычного приглашения для ввода или постоянного хранилища истории. Примеры используют числа, заданные в исходнике. Интерактивный ввод и история между запусками требуют возможностей вне стандартного языка.
