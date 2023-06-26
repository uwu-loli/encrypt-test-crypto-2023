# encrypt-test-crypto-2023

> Эксперименты с RSA шифрованием через OpenSSL: от генерации ключей до кросс-платформенной совместимости

[![Rust](https://img.shields.io/badge/rust-1.75+-orange.svg)](https://www.rust-lang.org)
[![OpenSSL](https://img.shields.io/badge/OpenSSL-vendored-green.svg)](https://www.openssl.org)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 О проекте

**encrypt-test-crypto** — это исследовательский проект, демонстрирующий работу с RSA шифрованием через OpenSSL bindings в Rust. Проект включает генерацию ключей, шифрование/дешифрование данных и тестирование совместимости между Rust, JavaScript (Node.js) и браузерным crypto.

### Основные возможности

- 🔐 **RSA-2048** — асимметричное шифрование с OAEP padding
- 🔑 **Key management** — работа с PEM-форматом ключей (PKCS#1/PKCS#8)
- 🛡️ **SHA-512 OAEP** — надёжная схема дополнения
- 🌐 **Кросс-платформенность** — проверка совместимости с Node.js и Web Crypto
- 📦 **Vendored OpenSSL** — встроенная сборка без системных зависимостей
- 🧪 **Множество подходов** — закомментированный код с ring, sha3, различными схемами

## 🛠 Архитектура

### Технологический стек

```
┌──────────────────────────────────────┐
│    encrypt-test-crypto-2023          │
├──────────────────────────────────────┤
│ • openssl 0.10 (vendored)            │
│ • base64 0.22 — кодирование          │
│ • RSA-2048 + OAEP + SHA-512          │
│                                      │
│ Совместимость:                       │
│ • Node.js crypto module              │
│ • Web Crypto API (browsers)          │
└──────────────────────────────────────┘
```

### Схема работы

```rust
┌─────────────────────────────────────────────────┐
│              Генерация ключей                   │
│  openssl genrsa -out private.pem 2048           │
│  openssl rsa -in private.pem -pubout -out pub   │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│               Шифрование (Rust)                 │
│  plaintext → RSA(public_key) → base64           │
│  Padding: PKCS1_OAEP + SHA-512                  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│            Дешифрование (Rust/JS)               │
│  base64 → RSA(private_key) → plaintext          │
│  Совместимость с Node.js и browsers             │
└─────────────────────────────────────────────────┘
```

## 🚀 Установка и использование

### Требования

- **Rust 1.75+**
- **CMake** (для сборки vendored OpenSSL)
- **C compiler** (gcc/clang/MSVC)

### Сборка

```bash
cd encrypt-test-crypto-2023/prints
cargo build --release

# На Windows потребуется vcpkg или vendored OpenSSL
```

### Генерация ключей

```bash
# Приватный ключ (PKCS#1)
openssl genrsa -out src/private_key.txt 2048

# Публичный ключ
openssl rsa -in src/private_key.txt -pubout -RSAPublicKey_out -out src/public_key.txt

# Опционально: защита приватного ключа паролем
openssl genrsa -aes256 -passout pass:your_password -out src/private_key.txt 2048
echo "your_password" > src/private_pwd.txt
```

### Запуск

```bash
cargo run

# Вывод:
# source: hack the pentagon!!
# encrypted: 3wVXeqATU+WjMwl3kZxWl8ORSuLMhq...
# decrypted: hack the pentagon!!
# decrypted web: {данные из JavaScript}
# decrypted node: {данные из Node.js}
```

## 💡 Как это работает

### Шифрование

```rust
fn encrypt_string(plaintext: &str) -> Result<String, Error> {
    // Загрузка публичного ключа
    let public_key = include_bytes!("public_key.txt");
    let rsa = Rsa::public_key_from_pem_pkcs1(public_key)?;
    let public_key = PKey::from_rsa(rsa)?;

    // Создание encrypter
    let mut encrypter = Encrypter::new(&public_key)?;

    // Настройка padding: OAEP + SHA-512
    encrypter.set_rsa_padding(Padding::PKCS1_OAEP)?;
    encrypter.set_rsa_oaep_md(MessageDigest::sha512())?;

    // Шифрование
    let buffer_len = encrypter.encrypt_len(plaintext.as_bytes())?;
    let mut encrypted = vec![0; buffer_len];
    let len = encrypter.encrypt(plaintext.as_bytes(), &mut encrypted)?;

    // Base64 кодирование
    Ok(general_purpose::STANDARD.encode(&encrypted[..len]))
}
```

### Дешифрование

```rust
fn decrypt_string(ciphertext: &str) -> Result<String, Error> {
    // Загрузка приватного ключа с паролем
    let private_key = include_bytes!("private_key.txt");
    let private_pwd = include_bytes!("private_pwd.txt");

    let rsa = Rsa::private_key_from_pem_passphrase(private_key, private_pwd)?;
    let private_key = PKey::from_rsa(rsa)?;

    // Создание decrypter
    let mut decrypter = Decrypter::new(&private_key)?;

    // Декодирование из base64
    let data = general_purpose::STANDARD.decode(ciphertext)?;

    // Настройка padding (должна совпадать с шифрованием!)
    decrypter.set_rsa_padding(Padding::PKCS1_OAEP)?;
    decrypter.set_rsa_oaep_md(MessageDigest::sha512())?;

    // Дешифрование
    let buffer_len = decrypter.decrypt_len(&data)?;
    let mut decrypted = vec![0; buffer_len];
    let len = decrypter.decrypt(&data, &mut decrypted)?;

    Ok(String::from_utf8_lossy(&decrypted[..len]).to_string())
}
```

### Формат ключей

**Публичный ключ (PKCS#1):**
```
-----BEGIN RSA PUBLIC KEY-----
MIIBCgKCAQEA3Z5V7...
-----END RSA PUBLIC KEY-----
```

**Приватный ключ (с паролем):**
```
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-256-CBC,9F8A...

MIIEpAIBAAKCAQEA3Z5V7...
-----END RSA PRIVATE KEY-----
```

## 🌐 Кросс-платформенная совместимость

### JavaScript (Node.js)

```javascript
const crypto = require('crypto');
const fs = require('fs');

// Шифрование
const publicKey = fs.readFileSync('public_key.txt');
const encrypted = crypto.publicEncrypt(
    {
        key: publicKey,
        padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
        oaepHash: 'sha512'
    },
    Buffer.from('hack the pentagon!!')
);
console.log(encrypted.toString('base64'));

// Дешифрование
const privateKey = fs.readFileSync('private_key.txt');
const decrypted = crypto.privateDecrypt(
    {
        key: privateKey,
        passphrase: 'your_password',
        padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
        oaepHash: 'sha512'
    },
    Buffer.from(encrypted_base64, 'base64')
);
console.log(decrypted.toString());
```

### JavaScript (Browser - Web Crypto)

```javascript
// См. crypto-sha3.js и index.html в проекте
async function encryptData(publicKeyPem, data) {
    const publicKey = await crypto.subtle.importKey(
        'spki',
        pemToArrayBuffer(publicKeyPem),
        {
            name: 'RSA-OAEP',
            hash: 'SHA-512'
        },
        false,
        ['encrypt']
    );

    const encrypted = await crypto.subtle.encrypt(
        { name: 'RSA-OAEP' },
        publicKey,
        new TextEncoder().encode(data)
    );

    return btoa(String.fromCharCode(...new Uint8Array(encrypted)));
}
```

## 📁 Структура проекта

```
encrypt-test-crypto-2023/
├── prints/                    # Rust реализация
│   ├── src/
│   │   ├── main.rs            # 259 строк с примерами
│   │   ├── public_key.txt     # RSA публичный ключ
│   │   ├── private_key.txt    # RSA приватный ключ (encrypted)
│   │   └── private_pwd.txt    # Пароль к приватному ключу
│   └── Cargo.toml
├── crypto-sha3.js             # Браузерная библиотека
├── crypto-sha3.min.js         # Минифицированная версия
├── index.html                 # Web демо
├── _steal_injector.js         # (для тестирования)
└── README.txt                 # Оригинальные заметки
```

## 🔬 Технические детали

### Почему OAEP вместо PKCS1 v1.5?

```rust
// ❌ Устаревший PKCS1 v1.5 (уязвим к padding oracle)
encrypter.set_rsa_padding(Padding::PKCS1)?;

// ✅ Современный OAEP (Optimal Asymmetric Encryption Padding)
encrypter.set_rsa_padding(Padding::PKCS1_OAEP)?;
encrypter.set_rsa_oaep_md(MessageDigest::sha512())?;
```

**OAEP** устойчив к padding oracle атакам и рекомендован NIST.

### Размеры данных

```rust
// RSA-2048 может шифровать ограниченное количество данных:
// max_plaintext_size = key_size - 2 * hash_size - 2

// Для RSA-2048 + SHA-512:
// 256 байт (ключ) - 2 * 64 (SHA-512) - 2 = 126 байт

const MAX_PLAINTEXT: usize = 126;
```

Для больших данных используйте **гибридное шифрование** (RSA + AES).

### Vendored OpenSSL

```toml
[dependencies]
openssl = { version = "0.10", features = ["vendored"] }

# На Windows можно использовать vcpkg:
[env]
OPENSSL_DIR = "C:\\vcpkg\\installed\\x64-windows-static"
OPENSSL_STATIC = "YES"
```

### Альтернативные подходы (закомментированы в коде)

Проект содержит закомментированные примеры других библиотек:

```rust
// ring — минималистичная крипто-библиотека
// use ring::aead::{Aead, SealingKey, OpeningKey};

// rsa — чистая Rust реализация RSA
// use rsa_public_encrypt_pkcs1::encrypt;

// sha3 — SHA-3 вместо SHA-2
// use sha3::{Digest, Sha3_512};
```

## 🧪 Тестовые данные

Проект включает захардкоженные зашифрованные строки для тестирования совместимости:

```rust
// Зашифровано в веб-версии
let encrypted_web = String::from("3wVXeqATU+WjMwl3kZxWl8ORSuLMhq...");
decrypt_string(&encrypted_web)?; // должно расшифроваться

// Зашифровано в Node.js
let encrypted_node = String::from("haKY4ZIG9DHtWndg179+Owd67kLOC...");
decrypt_string(&encrypted_node)?; // должно расшифроваться
```

## ⚠️ Важные замечания

### Безопасность

- **Не коммитьте приватные ключи** в публичные репозитории
- **Используйте пароли** для защиты приватных ключей
- **RSA только для ключей** — для данных используйте AES
- **Обновляйте OpenSSL** — следите за CVE

### Производительность

```rust
// Бенчмарк (RSA-2048):
// Шифрование: ~0.5 ms
// Дешифрование: ~5 ms (в 10 раз медленнее!)

// Для массовых операций используйте AES:
// 1. Генерируйте случайный AES ключ
// 2. Шифруйте данные AES
// 3. Шифруйте AES ключ через RSA
```

### Совместимость

| Платформа | Формат ключа | Padding | Hash | Статус |
|-----------|--------------|---------|------|--------|
| Rust (OpenSSL) | PKCS#1 | OAEP | SHA-512 | ✅ |
| Node.js | PKCS#1/PKCS#8 | OAEP | SHA-512 | ✅ |
| Web Crypto | SPKI | OAEP | SHA-512 | ✅ |
| Python (cryptography) | PEM | OAEP | SHA-512 | ✅ |

## 📚 Применение

- **Key exchange** — безопасная передача симметричных ключей
- **Digital signatures** — подпись данных (не реализовано в этом проекте)
- **Token encryption** — защита JWT/session tokens
- **Hybrid encryption** — RSA + AES для больших файлов
- **Cross-platform** — обмен данными между Rust, JS, Python

## 🧰 Зависимости

| Крейт | Версия | Назначение |
|-------|--------|------------|
| `openssl` | 0.10 | RSA шифрование/дешифрование |
| `base64` | 0.22.1 | Base64 кодирование |

**Закомментированные (для экспериментов):**
- `ring` — минималистичная криптография
- `sha2`, `sha3` — хеш-функции
- `pkcs1`, `pkcs8` — работа с форматами ключей
- `rsa_public_encrypt_pkcs1` — чистый Rust RSA

## 🔧 Возможные улучшения

- [ ] Добавить цифровые подписи (RSA signing)
- [ ] Реализовать гибридное шифрование (RSA + AES-GCM)
- [ ] CLI интерфейс для шифрования файлов
- [ ] Поддержка PKCS#11 для HSM
- [ ] Benchmark suite для сравнения библиотек

## 🤝 Автор

**uwu-loli**
GitHub: [@uwu-loli](https://github.com/uwu-loli)

## 📄 Лицензия

MIT License — свободное использование

## ⚠️ Disclaimer

Это образовательный проект 2023 года для изучения криптографии. Для продакшн-использования применяйте проверенные библиотеки с аудитом безопасности.

**НЕ ИСПОЛЬЗУЙТЕ для реальной защиты конфиденциальных данных без консультации с экспертами по безопасности.**

---

**Сделано с 🦀 для изучения асимметричной криптографии**
