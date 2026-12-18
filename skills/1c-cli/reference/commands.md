# Ключи пакетного режима — подробно

Проверено по документации платформы 8.3.x. Если ключ не срабатывает на конкретном
релизе — посмотри `1cv8.exe DESIGNER /?` или раздел «Командная строка запуска»
в документации своей версии.

## Подключение

| Ключ | Что |
|---|---|
| `/F "path"` | файловая база |
| `/S "srv\base"` | серверная база (`srv:1541\base`, если порт нестандартный) |
| `/N "user"` `/P "pass"` | пользователь ИБ |
| `/WA-` / `/WA+` | выключить/включить аутентификацию ОС |
| `/UC "code"` | код разрешения входа при установленной блокировке сеансов |
| `/IBConnectionString "File=...;"` | альтернатива /F, /S |

## DumpConfigToFiles

```
/DumpConfigToFiles <dir> [-Extension <имя> | -AllExtensions]
    [-Format Hierarchical|Plain]
    [-update] [-force]
    [-getChanges <file>] [-configDumpInfoForChanges <ConfigDumpInfo.xml>]
    [-listFile <file>]
    [-configDumpInfoOnly]
```

- `Hierarchical` — стандарт (каталоги по типам объектов). Используй его всегда.
- `-update` — выгружает только объекты, изменившиеся относительно
  `ConfigDumpInfo.xml` в каталоге. `-force` — если версия формата/файл
  ConfigDumpInfo не совпадает, сделать полную выгрузку вместо ошибки.
- `-getChanges` — только записать список изменений в файл, ничего не выгружая.
  `-configDumpInfoForChanges` позволяет сравнить с другим ConfigDumpInfo.xml.
- `-listFile` — выгрузить только перечисленные объекты (по одному полному имени
  на строку, напр. `Справочник.Номенклатура`).
- `-configDumpInfoOnly` — обновить только ConfigDumpInfo.xml.
- При `-AllExtensions` каждое расширение кладётся в подкаталог с его именем.

## LoadConfigFromFiles

```
/LoadConfigFromFiles <dir> [-Extension <имя> | -AllExtensions]
    [-Format Hierarchical|Plain]
    [-files "f1,f2"] [-listFile <file>] [-partial]
    [-updateConfigDumpInfo] [-NoCheck]
```

- Полная загрузка — без `-files/-listFile`. Заменяет конфигурацию целиком
  (объекты, которых нет в каталоге, будут удалены).
- `-listFile` — текстовый файл (UTF-8), одна строка = путь к файлу **относительно
  каталога выгрузки**, напр. `Catalogs\Номенклатура.xml`,
  `Catalogs\Номенклатура\Ext\ObjectModule.bsl`.
- `-partial` — частичная загрузка. В новых релизах платформа включает её сама при
  `-listFile`/`-files`, но указывать не вредно.
- `-updateConfigDumpInfo` — после загрузки обновить ConfigDumpInfo.xml в каталоге,
  чтобы последующий `-update` при выгрузке не считал загруженное изменением.
- Частичная загрузка **не удаляет** объекты и плохо переживает переименования.
  В этих случаях — полная загрузка.
- Если меняется состав подчинённых объектов (реквизиты, ТЧ, формы) — включай в
  список корневой XML объекта.
- Новый объект: в список нужно включить и его файлы, и `Configuration.xml`.
- Для расширения в выгрузке обязателен `Configuration.xml` с `ConfigurationExtensionPurpose`
  и префиксом; при первой загрузке расширение создаётся.

## UpdateDBCfg

```
/UpdateDBCfg [-Dynamic+|-Dynamic-] [-BackgroundStart|-BackgroundFinish|-BackgroundCancel]
    [-WarningsAsErrors] [-Server] [-Extension <имя> | -AllExtensions]
```

- Без него изменения остаются только в основной конфигурации (конфигурации
  Конфигуратора), а БД работает со старой.
- `-Dynamic+` — разрешить динамическое обновление (без монопольного режима),
  если изменения это позволяют.
- `-Server` — реструктуризация на сервере (серверные базы, быстрее).
- Можно ставить в той же строке после `/LoadConfigFromFiles` или `/LoadCfg`.

## cf / cfe

```
/DumpCfg <file.cf>                       основная конфигурация
/DumpCfg <file.cfe> -Extension <имя>     расширение
/DumpDBCfg <file.cf>                     конфигурация БД (а не основная)
/LoadCfg <file.cf>
/LoadCfg <file.cfe> -Extension <имя>
/CreateDistributionFiles -cffile <dist.cf> [-digisign <file>]
/UpdateCfg <file.cf|.cfu> [-Settings <file>] [-IncludeObjectsByUnresolvedRefs] [-ClearUnresolvedRefs] [-force]
```

- `/LoadCfg` полностью заменяет основную конфигурацию и **снимает поддержку** — для
  типовых на поддержке используй `/UpdateCfg` (обновление по поставке).
- `/LoadCfg` на базе, подключённой к хранилищу, — нельзя (сначала отключить).

## epf / erf

```
/DumpExternalDataProcessorOrReportToFiles <root.xml> <input.epf|.erf> [-Format Hierarchical|Plain]
/LoadExternalDataProcessorOrReportFromFiles <root.xml> <output.epf|.erf>
```

- Первый аргумент обеих команд — полный путь к корневому XML-файлу.
- Второй аргумент при выгрузке — исходный двоичный файл, при сборке — выходной.
- Используй `Hierarchical`, чтобы сохранить дерево модулей, форм, макетов и других
  ресурсов рядом с корневым XML. Платформа определяет расширение выходного файла
  по типу объекта в XML (`.epf` или `.erf`).
- Для запуска нужен доступ к подходящей ИБ через параметры `1c.ps1` или config.json.
  Команды работают с файлами внешнего объекта; обновление конфигурации БД не требуется.

Пример из корня проекта с обычным `srcDir`. Здесь `$cli` — абсолютный путь к
`scripts/1c.ps1` установленного скилла. Для другой настройки `srcDir` используй
фактический корень исходников.

```powershell
$epf = Join-Path (Get-Location).Path 'src\epf\ИмяОбработки'
$erf = Join-Path (Get-Location).Path 'src\erf\ИмяОтчёта'
New-Item -ItemType Directory -Force -Path $epf, $erf | Out-Null

# Первичная выгрузка полученных файлов в новые каталоги
& $cli /DumpExternalDataProcessorOrReportToFiles "$epf\ИмяОбработки.xml" "D:\incoming\ИмяОбработки.epf" -Format Hierarchical
& $cli /DumpExternalDataProcessorOrReportToFiles "$erf\ИмяОтчёта.xml" "D:\incoming\ИмяОтчёта.erf" -Format Hierarchical
```

После правок исходников первичная сборка из XML (когда выходных файлов ещё нет):

```powershell
& $cli /LoadExternalDataProcessorOrReportFromFiles "$epf\ИмяОбработки.xml" "$epf\ИмяОбработки.epf"
& $cli /LoadExternalDataProcessorOrReportFromFiles "$erf\ИмяОтчёта.xml" "$erf\ИмяОтчёта.erf"
```

После каждой команды проверь `$LASTEXITCODE` (0 — успех), лог и созданные файлы.
При повторной сборке используй временный выходной путь с тем же расширением и
замени файл в каталоге объекта только после успешной сборки. При повторной выгрузке
используй чистый каталог и сравни результат с текущими исходниками перед обновлением.

Справка платформы по [параметрам пакетного режима для внешних объектов](https://edt.1c.ru/dev/edt/2025.2/apidocs/com/_1c/g5/v8/dt/platform/services/core/runtimes/execution/impl/IRuntimeExecutionCommandOptions.html#DUMP_EXTERNAL_DATA_PROCESSOR_OR_REPORT_TO_FILES).

## dt

```
/DumpIB <file.dt>
/RestoreIB <file.dt>
```

Требуют монопольного режима. `/RestoreIB` уничтожает текущие данные базы.

## Прочее полезное

| Ключ | Что |
|---|---|
| `/CheckModules -ThinClient -Server -ExternalConnection ...` | синтаксический контроль модулей |
| `/CheckConfig -ConfigLogIntegrity -IncorrectReferences ...` | проверка конфигурации |
| `/ManageCfgSupport -disableSupport -force` | снять конфигурацию с поддержки |
| `/IBCheckAndRepair ...` | тестирование и исправление |
| `/DeleteCfg -Extension <имя>` / `-AllExtensions` | удалить расширение |
| `/Visible` | показать окно Конфигуратора (для отладки зависаний) |

## Коды и диагностика

- `result.txt` из `/DumpResult`: `0` — успех, `1` — ошибка.
- Типичные ошибки в логе:
  - «Ошибка установки монопольного режима» — в базе есть сеансы. Для серверной базы
    сеансы смотрят/завершают через `rac session list|terminate` (только с разрешения).
  - «Конфигурация базы данных не соответствует сохраненной конфигурации» — нужно
    `/UpdateDBCfg`.
  - «Неверный формат файла» при частичной загрузке — в listFile путь не относительно
    каталога выгрузки или не та кодировка.
- Если процесс висит — вероятно, ждёт диалог. Проверь, что указаны
  `/DisableStartupDialogs /DisableStartupMessages`, и запусти с `/Visible`.

## ibcmd (альтернатива без Конфигуратора)

Начиная с 8.3.14 есть автономная утилита `ibcmd` (работает без лицензии клиента,
в т.ч. на Linux). Набор подкоманд и их ключи заметно менялись между релизами —
перед использованием проверь `ibcmd help infobase config` на своей версии.
Базовые сценарии:

```
ibcmd infobase config export --db-path=D:\Bases\MyBase out\xml
ibcmd infobase config import --db-path=D:\Bases\MyBase out\xml
ibcmd infobase config apply  --db-path=D:\Bases\MyBase --force
ibcmd infobase dump   --db-path=... file.dt
ibcmd infobase restore --db-path=... file.dt
```

Для серверных баз ibcmd подключается к СУБД напрямую (`--dbms --db-server --db-name ...`).
По умолчанию в скилле используй `1cv8 DESIGNER`; ibcmd — если пользователь попросил
или Конфигуратор недоступен.
