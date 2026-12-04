# Оболочки PIXELMIND 1.0.0 для Windows x64

[Portable и установщик с указанными SHA-256](../javascript/README.md) используют **StdUtils 1.14 и Nsis7z 19.00** через интерфейс плагинов NSIS. На эти плагины и их использование распространяются условия LGPL. [Текст GNU LGPL 2.1](StdUtils/LGPL.txt) и [комплект исходников и пересборки](../source/windows-wrappers.zip) приложены.

## Компоненты и условия авторов

| Компонент | Portable | Setup | Программа удаления | Лицензии и уведомления |
| --- | --- | --- | --- | --- |
| Шаблоны electron-builder 26.15.3 с изменениями PIXELMIND | Да | Да | Да | [MIT](electron-builder/LICENSE) |
| NSIS 3.04 и System.dll | Да | Да | Да | [COPYING](NSIS/COPYING), [условия проекта](https://nsis.sourceforge.io/License) |
| nsDialogs.dll и nsExec.dll | — | Да | Да | [COPYING](NSIS/COPYING), zlib/libpng |
| [UAC 0.2.4c](https://nsis.sourceforge.io/UAC_plug-in), Anders | — | Да | Да | [zlib/libpng](UAC/License.txt) |
| [StdUtils 1.14](https://github.com/lordmulder/stdutils/releases/tag/1.14), © 2004–2018 LoRd_MuldeR | Да | Да | Да | [LGPL 2.1](StdUtils/LGPL.txt) или новее, [разъяснение автора](StdUtils/LGPL_CLARIFICATION.txt), [уведомление](StdUtils/ReadMe.txt), [BLAKE2](StdUtils/blake2/COPYING.txt), [RHash](StdUtils/rhash/COPYING.txt) |
| [Nsis7z 19.00](https://nsis.sourceforge.io/Nsis7z_plug-in), © 2009 brainsucker (Nik Medved), с изменениями Marek Mizanin и Stuart Welch. Код 7-Zip © 1999–2015 Igor Pavlov | Да | Да | — | [Автор указывает LGPL без номера версии](Nsis7z/nsis7z.txt). [LZMA SDK](Nsis7z/License.txt) объявлен общественным достоянием. |

Установщик настроен для текущего пользователя. Сохранены штатные команды создания и удаления ярлыков. Вызовы WinShell для дополнительных свойств ярлыков и очистки привязок к оболочке Windows исключены. В дистрибутивах и встроенной программе удаления отсутствуют WinShell.dll и elevate.exe.

## Замена библиотек

[Комплект пересборки Windows](../source/windows-wrappers.zip) содержит исходники плагинов и LZMA SDK, проекты C++, сценарии и параметры упаковки, значок приложения и инструкции для LLVM-MinGW и Visual Studio. Приложение извлекается из любого из двух исходных EXE. Для сборки StdUtils нужна библиотека интерфейса NSIS из архива автора. Проект Visual Studio использует также библиотеку компоновки VC6. В инструкции указаны адрес, SHA-256 и команды извлечения.

Раздел 6 LGPL 2.1 предусматривает возможность изменить работу, использующую библиотеку, для личного использования и провести обратную разработку для отладки таких изменений. Комплект позволяет заменить совместимые DLL и пересобрать оболочки локально. Условия каждого стороннего компонента приведены в таблице. Настоящее уведомление не устанавливает лицензию на всё приложение.

## Проверка состава

Выпуск использует [NSIS 3.0.4.1](https://github.com/electron-userland/electron-builder-binaries/releases/tag/nsis-3.0.4.1) и [nsis-resources 3.4.1](https://github.com/electron-userland/electron-builder-binaries/releases/tag/nsis-resources-3.4.1). Для всех трёх оболочек проверено побайтовое совпадение секции кода с модулем запуска NSIS x86 Unicode Deflate. Шесть DLL совпали с файлами из этих наборов, а UAC, StdUtils и Nsis7z дополнительно сверены с архивами авторов.

Обе DLL собраны из исходников через LLVM-MinGW 20261202 и встроены в тестовые оболочки. Новые SHA-256 DLL сверены в portable, установщике и программе удаления. Имена и SHA-256 всех 164 файлов приложения сохранились. Пересобранный portable запущен с тестовым профилем. Отдельный мини-установщик проверил вызовы обеих библиотек и запуск StdUtils из программы удаления.
