# ОТЧЕТ №15
**Тема:** Модульное тестирование движка Wizard, контракта `SimulationResult` и обработки ошибок ядра (`unittest`).  
**Выполнила:** студентка 2 курса Бойченко Вероника Алексеевна, группа ИКС-531  
**Дата:** 24.12.2026

---

## Что было сделано за неделю

* **Написала набор тестов `test_sim_cli.py` на стандартном `unittest` (без сторонних библиотек):**
  * Для эмуляции пользовательского ввода передала в `run_wizard(api, input_fn=...)` генератор ответов `fake_input()`, а вывод в консоль перехватила через `redirect_stdout`.
* **Покрыла тестами основные сценарии Этапа A:**
  * `test_wizard_defaults` — прохождение шагов по `Enter` и сверка итогового `SimulationSpec` с `api.get_default_spec()`.
  * `test_wizard_custom_and_back` — выбор вариантов по номеру, повторный запрос при невалидном вводе (`-5`) и возврат на предыдущий шаг по `b`.
  * `test_wizard_cancel` — отмена запуска на предпросмотре (`n`) и прерывание по `Ctrl+C` (`KeyboardInterrupt`) с возвратом `None`.
  * `test_result_structure` — проверка наличия обязательных полей в `SimulationResult.to_json()` и формирования путей к CSV-файлам без привязки к случайным метрикам заглушки.
  * `test_core_runtime_error_handled` — проверка перехвата исключения из `api.run()` и завершения работы с кодом `1`.

---

## Код тестов (`test_sim_cli.py`)

```python
import io
import unittest
from contextlib import redirect_stdout

from API_stub_2 import SimulationAPI
from sim_cli import execute_simulation, run_wizard


def fake_input(answers):
    iterator = iter(answers)
    return lambda prompt="": next(iterator)


class TestSimCLI(unittest.TestCase):
    def setUp(self):
        self.api = SimulationAPI()

    def test_wizard_defaults(self):
        with redirect_stdout(io.StringIO()):
            spec = run_wizard(self.api, input_fn=fake_input(["", "", "", "", "y"]))
        self.assertEqual(spec, self.api.get_default_spec())

    def test_wizard_custom_and_back(self):
        inputs = ["2", "-5", "2500", "12", "b", "15", "2", "y"]
        with redirect_stdout(io.StringIO()):
            spec = run_wizard(self.api, input_fn=fake_input(inputs))

        self.assertEqual(spec.scenario, "qos")
        self.assertEqual(spec.duration, 2500)
        self.assertEqual(spec.ues.count, 15)
        self.assertEqual(spec.scheduler.algorithm, "ProportionalFair")

    def test_wizard_cancel(self):
        with redirect_stdout(io.StringIO()):
            spec_no = run_wizard(self.api, input_fn=fake_input(["", "", "", "", "n"]))
            spec_ctrl_c = run_wizard(self.api, input_fn=lambda _: (_ for _ in ()).throw(KeyboardInterrupt))

        self.assertIsNone(spec_no)
        self.assertIsNone(spec_ctrl_c)

    def test_result_structure(self):
        spec = self.api.get_default_spec()
        with redirect_stdout(io.StringIO()):
            result = self.api.run(spec)
        data = result.to_json()

        for key in ("duration_tti", "algorithm", "num_ues", "jain_fairness", "files"):
            self.assertIn(key, data)
        self.assertEqual(data["files"]["main"], f"{spec.stats.file_prefix}.csv")

    def test_core_runtime_error_handled(self):
        def broken_runner():
            raise TypeError("DiagonalWalk: missing required args")

        broken_api = SimulationAPI(runner_factory=broken_runner)
        spec = broken_api.get_default_spec()

        buf = io.StringIO()
        with redirect_stdout(buf), self.assertRaises(SystemExit) as cm:
            execute_simulation(spec, broken_api, json_mode=False)

        self.assertEqual(cm.exception.code, 1)
        self.assertIn("TypeError", buf.getvalue())


if __name__ == "__main__":
    unittest.main()
```

---

## Пример запуска в консоли

```bash
python3 -m unittest -v test_sim_cli.py
```

```text
test_core_runtime_error_handled (test_sim_cli.TestSimCLI) ... ok
test_result_structure (test_sim_cli.TestSimCLI) ... ok
test_wizard_cancel (test_sim_cli.TestSimCLI) ... ok
test_wizard_custom_and_back (test_sim_cli.TestSimCLI) ... ok
test_wizard_defaults (test_sim_cli.TestSimCLI) ... ok

----------------------------------------------------------------------
Ran 5 tests in 1.008s

OK
```
