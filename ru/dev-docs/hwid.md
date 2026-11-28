# HWID (Hardware ID)

Аппаратный идентификатор устройства, используемый для привязки подписок к конкретным устройствам и отслеживания активных подключений.

## Формат

HWID — строка в формате UUID (`8-4-4-4-12`, верхний регистр). Клиент форматирует первые 32 символа hex-дайджеста SHA-256 в UUID. Исходный идентификатор зависит от платформы. Формат на всех платформах одинаков — 36 символов с дефисами, например `270DD26E-160D-4257-B8AC-654800E12F24`.

## Генерация по платформам

### Android

**Компоненты** (объединяются через `|`):

| Компонент | Источник |
|---|---|
| Android ID | `Settings.Secure.ANDROID_ID` |
| Производитель | `Build.MANUFACTURER` |
| Модель | `Build.MODEL` |
| Бренд | `Build.BRAND` |
| Устройство | `Build.DEVICE` |
| Продукт | `Build.PRODUCT` |
| Плата | `Build.BOARD` |
| Оборудование | `Build.HARDWARE` |

**Алгоритм:**
```
deviceId = SHA256("androidId|manufacturer|model|brand|device|product|board|hardware")
hwid = hashToUuid(SHA256("incy_hwid_" + deviceId))   // hex → UUID 8-4-4-4-12
```

Если `ANDROID_ID` недоступен или непригоден, приложение один раз генерирует случайный `deviceId` для этой установки и вычисляет HWID из него. Очистка данных или переустановка может изменить такой HWID.

**Хранение:** `deviceId` и HWID в EncryptedSharedPreferences.

### Desktop (Linux)

**Компоненты** (объединяются через `|`):

| Компонент | Источник |
|---|---|
| Machine ID | `/etc/machine-id` |
| Hostname | `HOSTNAME` или содержимое `/etc/hostname` |
| OS | `System.getProperty("os.name")` |
| Архитектура | `System.getProperty("os.arch")` |
| Пользователь | `System.getProperty("user.name")` |

### Desktop (Windows)

**Компоненты** (объединяются через `|`):

| Компонент | Источник |
|---|---|
| Machine GUID | `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid` |
| Hostname | `COMPUTERNAME` |
| OS | `System.getProperty("os.name")` |
| Архитектура | `System.getProperty("os.arch")` |
| Пользователь | `System.getProperty("user.name")` |

**Алгоритм (Linux/Windows):**
```
deviceId = SHA256("machineId|hostname|os|arch|user")
hwid = hashToUuid(SHA256("incy_hwid_" + deviceId))   // hex → UUID 8-4-4-4-12
```

**Результат:** UUID (36 символов, верхний регистр)
**Хранение:** исходный ID в `{configDir}/device_id`, итоговый HWID в `{configDir}/hwid`.

### iOS

**Компоненты:**

| Компонент | Источник |
|---|---|
| Vendor ID | `UIDevice.current.identifierForVendor` |
| Имя устройства | Модель устройства |

**Алгоритм:**
```
raw = "incy_hwid_{vendorID}-{deviceName}"
hwid = hashToUuid(SHA256(raw))   // hex → UUID 8-4-4-4-12
```

**Результат:** UUID (36 символов, верхний регистр)

Для iOS и tvOS при отсутствии Vendor ID используется случайный UUID как исходное значение. Приложение сохраняет итоговый HWID в Keychain и использует его, пока сохранённое значение доступно.

> Формат одинаков на всех платформах — UUID из SHA-256 хеша. `shortHWID` (первые 8 символов) используется только для отображения.

## Использование

### HTTP-заголовки запроса

При включённой отправке HWID приложение добавляет заголовки к запросам подписки:

```http
x-hwid: <hwid>
x-device-os: <platform>
x-ver-os: <os_version>
x-device-model: <model>
```

### Premium API — проверка лимита устройств

При запросе конфигурации провайдера клиент передаёт хеш HWID:

```http
GET /api/subscription/config?h=<domainHash>&hwid=<sha256(hwid)>
```

Сервер ищет пару «`hwidHash` + хеш домена» и учитывает общий счётчик устройств провайдера при проверке [лимита устройств](premium-api.md#лимиты-устройств).

### Поле `hwidHash` в регистрации

При регистрации устройства помимо сырого `hwid` сервер хранит `hwidHash = SHA256(hwid)`. Это позволяет находить устройство по хешу без знания исходного идентификатора.

### Принудительная отправка

Провайдер может включить принудительную отправку HWID через Premium API:

```json
{
    "settings": {
        "alwaysHwidEnable": true
    }
}
```

При этом пользователь не может отключить отправку HWID для данной подписки.

## Short HWID

Для отображения в UI используются первые 8 символов HWID.
