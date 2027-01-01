# fairseq-windows-prebuild

[English](README.md) | **Русский**

Предсобранные колёса (wheels) `fairseq` для Windows x64 — установка через `pip` без Microsoft C++ Build Tools.

## Доступные сборки (Windows x64)

| Python | Версия fairseq | Тег релиза | Команда установки |
| --- | --- | --- | --- |
| 3.10 | `0.12.2` | [`0.12.2`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2/fairseq-0.12.2-cp310-cp310-win_amd64.whl` |
| 3.11 | `0.12.3` ([One-sixth/fairseq](https://github.com/One-sixth/fairseq)) | [`0.12.2-py311-312`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2-py311-312) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp311-cp311-win_amd64.whl` |
| 3.12 | `0.12.3` ([One-sixth/fairseq](https://github.com/One-sixth/fairseq)) | [`0.12.2-py311-312`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2-py311-312) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp312-cp312-win_amd64.whl` |

## Быстрая установка

1. Сначала установите совместимую версию PyTorch и torchaudio (с поддержкой `torch.jit.script`, например PyTorch `2.6.0` CPU или CUDA):
   ```bash
   pip install torch==2.6.0 torchaudio==2.6.0
   ```
2. Установите wheel `fairseq` под вашу версию Python из таблицы выше, например (для Python 3.12):
   ```bash
   pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp312-cp312-win_amd64.whl
   ```
3. Проверьте установку:
   ```bash
   python -c "import fairseq; from fairseq import checkpoint_utils; print(fairseq.__version__)"
   ```

## Примечания

- **Сборки для Python 3.11 / 3.12** собраны из форка [`One-sixth/fairseq`](https://github.com/One-sixth/fairseq) (`0.12.3`), где исправлена ошибка `mutable default` в `CommonConfig` на Python 3.11+ и обновлены ограничения `hydra-core` / `omegaconf`.
- Собрано на Windows 11 x64 с VS 2022 Build Tools (MSVC 14.44) и заголовками PyTorch 2.6.0 CPU; работает на Windows 10 и Windows 11.
- В состав включены все 6 нативных расширений (`libbleu`, `libbase`, `libnat`, `data_utils_fast`, `token_block_utils_fast`, `alignment_train_cpu_binding`).
