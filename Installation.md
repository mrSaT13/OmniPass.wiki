# Installation

## Вариант 1: готовый APK
1. Открой [Releases](https://github.com/mrSaT13/OmniPass/releases) и скачай `app-debug.apk`.
2. На телефоне разреши «Установку из неизвестных источников» для браузера.
3. Установи. Обновления — вручную новым APK (данные сохраняются).

## Вариант 2: сборка из исходников
Требования: **JDK 17**, Android SDK (`platforms;android-35`, `build-tools;35.0.0`), minSdk 26.

```powershell
# 1. Указать путь к SDK
"sdk.dir=C:\Users\you\AppData\Local\Android\Sdk" | Out-File -Encoding ascii local.properties

# 2. Правильная Java (важно!)
$env:JAVA_HOME = 'C:\Program Files\Eclipse Adoptium\jdk-17.0.19.10-hotspot'

# 3. Сборка
.\gradlew.bat assembleDebug
# APK: app\build\outputs\apk\debug\app-debug.apk
```

## Типичные проблемы
| Симптом | Причина и лечение |
|---|---|
| `What went wrong: 25.0.2` | Gradle запущен на JDK 25. Поставь `JAVA_HOME` на JDK 17 |
| `Could not read workspace metadata ... metadata.bin` | Битый кэш. Удали `.gradle` в проекте и `%USERPROFILE%\.gradle\caches\<версия>` |
| `Unresolved reference: kotlinOptions / compilerOptions` | Не трогай блок `kotlinOptions` в `app/build.gradle.kts` — он рабочий |
| Эмулятор без камеры | Сканер тестируй на реальном устройстве |