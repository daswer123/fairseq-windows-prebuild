# fairseq-windows-prebuild

**English** | [Русский](README.ru.md)

Prebuilt Windows x64 wheels for `fairseq` — install directly with `pip` without Microsoft C++ Build Tools.

## Available Wheels (Windows x64)

| Python | fairseq version | Release tag | Install command |
| --- | --- | --- | --- |
| 3.10 | `0.12.2` | [`0.12.2`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2/fairseq-0.12.2-cp310-cp310-win_amd64.whl` |
| 3.11 | `0.12.3` ([One-sixth/fairseq](https://github.com/One-sixth/fairseq)) | [`0.12.2-py311-312`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2-py311-312) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp311-cp311-win_amd64.whl` |
| 3.12 | `0.12.3` ([One-sixth/fairseq](https://github.com/One-sixth/fairseq)) | [`0.12.2-py311-312`](https://github.com/daswer123/fairseq-windows-prebuild/releases/tag/0.12.2-py311-312) | `pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp312-cp312-win_amd64.whl` |

## Quick Install

1. Install a compatible PyTorch & torchaudio version first (with `torch.jit.script` support, e.g. PyTorch `2.6.0` CPU or CUDA):
   ```bash
   pip install torch==2.6.0 torchaudio==2.6.0
   ```
2. Install the matching `fairseq` wheel for your Python version from the table above, for example (Python 3.12):
   ```bash
   pip install https://github.com/daswer123/fairseq-windows-prebuild/releases/download/0.12.2-py311-312/fairseq-0.12.3-cp312-cp312-win_amd64.whl
   ```
3. Verify the installation:
   ```bash
   python -c "import fairseq; from fairseq import checkpoint_utils; print(fairseq.__version__)"
   ```

## Notes

- **Python 3.11 / 3.12 builds** are compiled from [`One-sixth/fairseq`](https://github.com/One-sixth/fairseq) (`0.12.3`), which fixes the Python 3.11+ `mutable default` error in `CommonConfig` and relaxes `hydra-core` / `omegaconf` constraints.
- Built on Windows 11 x64 with VS 2022 Build Tools (MSVC 14.44) and PyTorch 2.6.0 CPU headers; works on Windows 10 and Windows 11.
- All 6 native extensions are included (`libbleu`, `libbase`, `libnat`, `data_utils_fast`, `token_block_utils_fast`, `alignment_train_cpu_binding`).
