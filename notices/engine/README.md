# Библиотеки локального движка PIXELMIND 1.0.0

Эта ведомость относится к Windows x64, сборка `manual-20261204-113757-297-13688`. SHA-256 файла `pixelmind-engine.exe` — `F156A574FCCE4D1D6F90678B0657747430B573BA3607EFEC096A12CD0C9589A8`.

[91 файл с хешами и источниками](engine-files.tsv) · [65 уведомлений из Python-пакетов](wheel-notices.tsv) · [Сведения о сборке и условиях](REVIEW.md)

PIXELMIND использует перечисленные компоненты на условиях их авторов. Тексты лицензий и уведомлений приведены на языке оригинала. Они относятся к соответствующим компонентам. Состав электронного интерфейса и установщика рассматривается отдельно.

## Среда выполнения

- [CPython 3.12.13](CPython-LICENSE.txt). Библиотеки Python совпали по SHA-256 с официальным [Windows x64 install_only_stripped от 3 марта 2026 года](https://github.com/astral-sh/python-build-standalone/releases/tag/20260303). Из полной поставки того же выпуска взяты уведомления для [bzip2](native/bzip2.txt), [Expat](native/expat.txt), [libffi](native/libffi.txt), [liblzma](native/liblzma.txt), [mpdecimal](native/mpdecimal.txt), [OpenSSL 3](native/openssl-3.txt), [SQLite](native/sqlite.txt) и [zlib](native/zlib.txt).
- [PyInstaller 6.22.2](PyInstaller-COPYING.txt). Текст включает GPL, исключение для загрузчика и вспомогательных файлов, а также Apache 2.0 для встроенных обработчиков запуска.
- Для Windows требуется системный UCRT и установленный [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). Движок использует эти компоненты из Windows. [Изменения в сборке NumPy](REVIEW.md#microsoft)

## Нативные компоненты

- [Pillow](packages/pillow/01-LICENSE.txt) включает уведомления для Brotli, FreeType, HarfBuzz, Little CMS, libavif, dav1d, libyuv, libjpeg-turbo, libpng, libwebp, OpenJPEG, TIFF, XZ и zlib-ng. Для кодировщика AOM 3.14.1 добавлены [LICENSE](native/aom-LICENSE.txt), [PATENTS](native/aom-PATENTS.txt) и [AUTHORS](native/aom-AUTHORS.txt) из [исходной поставки](https://aomedia.googlesource.com/aom/+/refs/tags/v3.14.1/).
- [NumPy](packages/numpy/01-LICENSE.txt) содержит уведомления об OpenBLAS, LAPACK и среде выполнения GCC, включая текст исключения GCC Runtime Library Exception. Отдельные лицензии для вспомогательных библиотек и генераторов случайных чисел перечислены в таблице ниже.
- PyYAML использует [LibYAML 0.2.5](native/libyaml.txt). [Исходный текст лицензии](https://github.com/yaml/libyaml/blob/0.2.5/License)
- Pydantic Core использует Rust 1.98.0. Сведения о Rust — [COPYRIGHT](native/rust-COPYRIGHT.txt), [MIT](native/rust-LICENSE-MIT.txt), [Apache 2.0](native/rust-LICENSE-APACHE.txt), [уведомления для стандартной библиотеки](native/rust-COPYRIGHT-library.html). Для использованных или потенциально включённых зависимостей собраны [версии и хеши архивов](native/rust-packages.tsv) и [тексты лицензий](native/rust-notices.txt). Подробнее о границах проверки — в [обзоре](REVIEW.md#rust).
- Certifi распространяется на условиях [MPL 2.0](MPL-2.0.txt). [Исходный код и пакет сертификатов этой версии](https://pypi.org/project/certifi/2026.10.23/#files) доступны бесплатно в архиве `certifi-2026.10.23.tar.gz`. SHA-256 архива — `a9895e6e2758b371e0545e321a3a8fd1fcfd9829ada8824a936dfb16aaaf36cd`.

## Acknowledgments

This software is based in part on the work of the Independent JPEG Group.

Portions of this software are copyright © 2026 The FreeType Project (https://freetype.org). All rights reserved.

This product includes software developed by the University of California, Berkeley and its contributors.

## Пакеты Python

В архиве движка найдены модули всех 25 пакетов. Даже если включена лишь часть пакета, здесь приведён комплект уведомлений его установленной версии. Названия лицензий в таблице даны для ориентира. К отдельным файлам внутри пакета могут применяться дополнительные условия. Номера ведут к текстам уведомлений, а [ведомость](wheel-notices.tsv) указывает их первоначальные имена и SHA-256.

| Пакет и версия | Лицензия пакета | Уведомления |
| --- | --- | --- |
| PyYAML 6.0.3 | MIT | [1](packages/PyYAML/01-LICENSE.txt) |
| Pygments 2.21.0 | BSD-2-Clause | [1](packages/Pygments/01-AUTHORS.txt) · [2](packages/Pygments/02-LICENSE.txt) |
| annotated-doc 0.0.5 | MIT | [1](packages/annotated-doc/01-LICENSE.txt) |
| annotated-types 0.8.0 | MIT | [1](packages/annotated-types/01-LICENSE.txt) |
| anyio 4.15.1 | MIT | [1](packages/anyio/01-LICENSE.txt) |
| certifi 2026.10.23 | MPL-2.0 | [1](packages/certifi/01-LICENSE.txt) |
| charset-normalizer 3.5.1 | MIT | [1](packages/charset-normalizer/01-LICENSE.txt) |
| click 8.5.0 | BSD-3-Clause | [1](packages/click/01-LICENSE.txt) |
| fastapi 0.141.1 | MIT | [1](packages/fastapi/01-LICENSE.txt) |
| h11 0.16.0 | MIT | [1](packages/h11/01-LICENSE.txt) |
| httpcore 1.0.9 | BSD-3-Clause | [1](packages/httpcore/01-LICENSE.txt) |
| httpx 0.28.1 | BSD-3-Clause | [1](packages/httpx/01-LICENSE.txt) |
| idna 3.19 | BSD-3-Clause | [1](packages/idna/01-LICENSE.txt) |
| numpy 2.5.3 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | [1](packages/numpy/01-LICENSE.txt) · [2](packages/numpy/02-LICENSE.txt) · [3](packages/numpy/03-COPYING.txt) · [4](packages/numpy/04-LICENSE.txt) · [5](packages/numpy/05-dragon4_LICENSE.txt) · [6](packages/numpy/06-LICENSE.txt) · [7](packages/numpy/07-LICENSE.txt) · [8](packages/numpy/08-LICENSE.txt) · [9](packages/numpy/09-LICENSE.txt) · [10](packages/numpy/10-LICENSE.txt) · [11](packages/numpy/11-LICENSE.txt) · [12](packages/numpy/12-LICENSE.txt) · [13](packages/numpy/13-LICENSE.txt) · [14](packages/numpy/14-LICENSE.txt) · [15](packages/numpy/15-LICENSE.txt) · [16](packages/numpy/16-LICENSE.txt) · [17](packages/numpy/17-LICENSE.txt) · [18](packages/numpy/18-LICENSE.txt) · [19](packages/numpy/19-LICENSE.txt) · [20](packages/numpy/20-LICENSE.txt) |
| packaging 26.3 | Apache-2.0 OR BSD-2-Clause | [1](packages/packaging/01-LICENSE.txt) · [2](packages/packaging/02-LICENSE.APACHE.txt) · [3](packages/packaging/03-LICENSE.BSD.txt) |
| pillow 13.0.0 | MIT-CMU | [1](packages/pillow/01-LICENSE.txt) |
| pydantic 2.13.5 | MIT | [1](packages/pydantic/01-LICENSE.txt) |
| pydantic_core 2.46.5 | MIT | [1](packages/pydantic_core/01-LICENSE.txt) |
| pytest 9.2.0 | MIT | [1](packages/pytest/01-LICENSE.txt) |
| requests 2.34.2 | Apache-2.0 | [1](packages/requests/01-LICENSE.txt) · [2](packages/requests/02-NOTICE.txt) |
| setuptools 84.2.1 | MIT | [1](packages/setuptools/01-LICENSE.txt) · [2](packages/setuptools/02-LICENSE.txt) · [3](packages/setuptools/03-LICENSE.txt) · [4](packages/setuptools/04-LICENSE.txt) · [5](packages/setuptools/05-LICENSE.txt) · [6](packages/setuptools/06-LICENSE.txt) · [7](packages/setuptools/07-LICENSE.txt) · [8](packages/setuptools/08-LICENSE.txt) · [9](packages/setuptools/09-LICENSE.txt) · [10](packages/setuptools/10-LICENSE.APACHE.txt) · [11](packages/setuptools/11-LICENSE.BSD.txt) · [12](packages/setuptools/12-LICENSE.txt) · [13](packages/setuptools/13-LICENSE.txt) · [14](packages/setuptools/14-LICENSE.txt) · [15](packages/setuptools/15-LICENSE.txt) · [16](packages/setuptools/16-NOTICE.txt) · [17](packages/setuptools/17-NOTICE.txt) |
| starlette 1.6.0 | BSD-3-Clause | [1](packages/starlette/01-LICENSE.txt) |
| typing-inspection 0.4.4 | MIT | [1](packages/typing-inspection/01-LICENSE.txt) |
| typing_extensions 4.16.0 | PSF-2.0 | [1](packages/typing_extensions/01-LICENSE.txt) |
| urllib3 2.8.0 | MIT | [1](packages/urllib3/01-LICENSE.txt) |
| uvicorn 0.52.4 | BSD-3-Clause | [1](packages/uvicorn/01-LICENSE.txt) |
