# Encryptor 扩展 API Wiki

本文档说明 Encryptor 扩展 API 的类层次、构造函数、数据方法、流式方法和辅助方法。

用户侧命令参数请查看 [WIKI.md](WIKI.md)，扩展清单、构建脚本和 `buildpack` 说明请查看 [API HTML 文档](example-extension/api.html)。

## 目录

- [API 总览](#api-总览)
- [扩展入口类](#扩展入口类)
- [ExtendEncoder](#extendencoder)
- [ExtendEncryptor](#extendencryptor)
- [ExtendHashAlgorithm](#extendhashalgorithm)
- [选项 options](#选项-options)
- [字节数组约定](#字节数组约定)
- [流式处理](#流式处理)
- [构造函数和加载要求](#构造函数和加载要求)
- [入口与清单对应关系](#入口与清单对应关系)
- [最小实现示例](#最小实现示例)

## API 总览

扩展 API 位于 `com.user114514.encryptor_api` 包中，通用基类位于 `com.user114514.encryptor.utils` 包中。

```text
com.user114514.encryptor_api.ExtendEncoder
  -> com.user114514.encryptor.utils.GeneralEncoder

com.user114514.encryptor_api.ExtendEncryptor
  -> com.user114514.encryptor.utils.GeneralEncryptor

com.user114514.encryptor_api.ExtendHashAlgorithm
  -> com.user114514.encryptor.utils.GeneralHashAlgorithm
```

三种扩展类型与清单中的 `algorithmType` 对应：

| 扩展基类 | `algorithmType` | 用途  |
| --- | --- | --- |
| `ExtendEncoder` | `encode` | 可逆或不可逆的编码/解码转换。 |
| `ExtendEncryptor` | `encrypt` | 使用密钥进行加密和解密。 |
| `ExtendHashAlgorithm` | `hash` | 生成数据摘要。 |

## 扩展入口类

入口类必须满足以下条件：

- 是 `public` 类。
- 继承与清单 `algorithmType` 匹配的扩展基类。
- 包名和类名与清单中的 `entrance` 完全一致。
- 提供无参构造函数，或者提供一个 `Map<String, String>` 参数的构造函数。
- 必须被编译到扩展核心 JAR 中。

推荐同时提供两个构造函数：

```java
public MyAlgorithm() {
    super();
}

public MyAlgorithm(Map<String, String> options) {
    super(options);
}
```

程序加载入口时会优先寻找无参构造函数。使用无参构造函数时，程序随后调用 `setOptions(options)`；如果没有无参构造函数，则尝试调用 `Map<String, String>` 构造函数。

## ExtendEncoder

完整类名：

```java
com.user114514.encryptor_api.ExtendEncoder
```

它继承 `GeneralEncoder`，用于编码器扩展。

### 抽象数据方法

```java
public abstract byte[] encode(byte[] data);

public abstract byte[] decode(byte[] data)
        throws DamagedDataException;
```

| 方法  | 说明  |
| --- | --- |
| `encode` | 将输入字节转换为编码结果。 |
| `decode` | 将编码结果还原为原始字节；无法还原时可以抛出 `DamagedDataException`。 |

编码器是否可逆由实现类决定，但如果实现了 `decode`，应保证编码和解码的格式约定一致。

### 流式方法

```java
public boolean supportedStreaming();

public void encodeStreaming(
        InputStream is,
        OutputStream os,
        int bufferSize) throws Exception;

public void decodeStreaming(
        InputStream is,
        OutputStream os,
        int bufferSize) throws Exception;
```

默认 `supportedStreaming()` 返回 `false`，基类的两个流式方法不提供实际处理能力。实现流式算法时需要：

1. 覆盖 `supportedStreaming()` 并返回 `true`。
2. 覆盖 `encodeStreaming` 和 `decodeStreaming`。
3. 从 `is` 读取输入。
4. 将结果写入 `os`。
5. 使用 `bufferSize` 创建合法的缓冲区大小。
6. 不要关闭由主程序传入的输入流和输出流。

### 字符串辅助方法

`GeneralEncoder` 提供以下辅助方法：

```java
public String encodeToString(byte[] data, Charset charset);

public String encodeToStringUTF8(byte[] data);

public String stringEncodeToString(
        String strData,
        Charset charset);

public String stringEncodeToStringUTF8(String strData);

public byte[] decodeToBytes(
        String encodeStr,
        Charset charset) throws DamagedDataException;

public byte[] decodeToBytesUTF8(
        String encodeStr) throws DamagedDataException;

public String decodeToStringUTF8(
        String encodeStr) throws DamagedDataException;
```

## ExtendEncryptor

完整类名：

```java
com.user114514.encryptor_api.ExtendEncryptor
```

它继承 `GeneralEncryptor`，用于需要密钥的加密扩展。

### 抽象数据方法

```java
public abstract byte[] encrypt(byte[] data, byte[] key);

public abstract byte[] decrypt(byte[] data, byte[] key)
        throws DamagedDataException;
```

| 方法  | 说明  |
| --- | --- |
| `encrypt` | 使用 `key` 加密 `data`。 |
| `decrypt` | 使用 `key` 解密 `data`；数据损坏时可以抛出 `DamagedDataException`。 |

密钥的长度、格式和验证规则由具体算法决定。实现类应明确处理空密钥和不支持的密钥长度。

### 流式方法

```java
public boolean supportedStreaming();

public void encryptStreaming(
        InputStream is,
        OutputStream os,
        byte[] key,
        int bufferSize) throws Exception;

public void decryptStreaming(
        InputStream is,
        OutputStream os,
        byte[] key,
        int bufferSize) throws Exception;
```

实现流式加密时，必须保证流式处理和普通字节数组处理的格式兼容。对于需要在输出末尾写入认证标签、校验值或其他元数据的算法，应在文档中说明格式。

### 字符串辅助方法

```java
public String strEncrypt(
        String data,
        String key,
        Charset charset);

public String strDecrypt(
        String data,
        String key,
        Charset charset)
        throws DamagedDataException;

public String strEncryptUTF8(
        String data,
        String key);

public String strDecryptUTF8(
        String data,
        String key)
        throws DamagedDataException;
```

字符串辅助方法会按照指定字符集把字符串转换为字节，再调用 `encrypt` 或 `decrypt`。

## ExtendHashAlgorithm

完整类名：

```java
com.user114514.encryptor_api.ExtendHashAlgorithm
```

它继承 `GeneralHashAlgorithm`，用于哈希扩展。

### 哈希方法

```java
public abstract byte[] hash(byte[] data)
        throws Exception;

public abstract byte[] hash(byte[] data, byte[] salt)
        throws Exception;
```

| 方法  | 说明  |
| --- | --- |
| `hash(data)` | 对数据执行无盐哈希。 |
| `hash(data, salt)` | 对数据执行带盐哈希。盐值语义由具体算法定义。 |

盐值不一定等同于密钥。普通追加盐、预置盐、HMAC 密钥和其他盐值方案的结果可能完全不同，使用者必须根据算法说明选择参数。

### 流式方法

当前通用哈希基类的签名为：

```java
public boolean supportedStreaming();

public void hashStreaming(
        InputStream is,
        OutputStream os,
        int bufferSize);

public void hashStreaming(
        InputStream is,
        OutputStream os,
        int bufferSize,
        byte[] salt);
```

与编码器和加密器不同，当前哈希基类的两个流式方法签名没有声明 `throws Exception`。实现类可以抛出运行时异常，但不能在覆盖方法中新增受检异常声明。

流式哈希实现应将最终摘要字节写入 `os`。例如 SHA-256 的结果通常是 32 字节，而不是十六进制字符串；是否转换为十六进制由命令输出选项决定。

## 选项 options

三个通用基类都支持：

```java
public GeneralX setOptions(Map<String, String> options);
```

其中 `GeneralX` 分别代表 `GeneralEncoder`、`GeneralEncryptor` 或 `GeneralHashAlgorithm`。

选项来源于命令行的动态参数：

```text
--options=name=value
```

构造函数和 `setOptions` 接收的 Map 中，键和值都是字符串。扩展应自行完成类型转换和默认值处理：

```java
String mode = options == null
        ? null
        : options.get("mode");
```

当前字段可见性：

| 基类  | `options` 可见性 |
| --- | --- |
| `GeneralEncoder` | `protected` |
| `GeneralEncryptor` | `protected` |
| `GeneralHashAlgorithm` | `public` |

扩展不应修改传入 Map 的结构，也不应把敏感密钥打印到日志中。

## 字节数组约定

所有核心算法方法都以 `byte[]` 为主要数据类型：

- `byte[]` 表示原始字节，不自动代表 UTF-8 文本。
- 文本转换必须明确指定 `Charset`。
- 二进制结果不应直接用默认字符集转换为字符串。
- 需要可打印结果时，应使用十六进制或 Base64 等编码。
- 编码器的 `encode` 和 `decode` 是否保持长度不变由算法决定。
- 哈希结果通常是固定长度，不能假设它是文本。

## 流式处理

流式方法的通用参数含义：

| 参数  | 类型  | 说明  |
| --- | --- | --- |
| `is` | `InputStream` | 主程序提供的输入流。 |
| `os` | `OutputStream` | 主程序提供的输出流。 |
| `key` | `byte[]` | 加密器使用的密钥。 |
| `salt` | `byte[]` | 哈希器使用的盐值。 |
| `bufferSize` | `int` | 建议使用的缓冲区大小，单位为字节。 |

实现时应注意：

- 不要关闭 `is` 或 `os`，流的生命周期由调用方管理。
- 不要忽略 `read` 的实际返回长度。
- 不要把缓冲区的未使用部分写入摘要或输出。
- 输入为空时也应给出定义明确的结果。
- `bufferSize` 小于或等于零时应拒绝处理或使用明确的安全默认值。
- 流式结果应与同一算法的普通方法保持相同的数据格式。

通用的读取结构如下：

```java
byte[] buffer = new byte[bufferSize];
int read;
while ((read = is.read(buffer)) != -1) {
    // 只处理 buffer[0..read)，不要处理未使用区域。
}
```

## 构造函数和加载要求

主程序加载入口时支持两种构造器形式：

```java
public MyAlgorithm();
public MyAlgorithm(Map<String, String> options);
```

推荐实现：

```java
public final class MyEncoder extends ExtendEncoder {
    public MyEncoder() {
        super();
    }

    public MyEncoder(Map<String, String> options) {
        super(options);
    }

    @Override
    public byte[] encode(byte[] data) {
        return data.clone();
    }

    @Override
    public byte[] decode(byte[] data) {
        return data.clone();
    }
}
```

如果同时提供两个构造函数，主程序会优先使用无参构造函数，并随后设置选项。无参构造函数中不要依赖尚未设置的选项。

## 入口与清单对应关系

| 清单值 | 入口基类 | 必须实现的方法 |
| --- | --- | --- |
| `encode` | `ExtendEncoder` | `encode`、`decode` |
| `encrypt` | `ExtendEncryptor` | `encrypt`、`decrypt` |
| `hash` | `ExtendHashAlgorithm` | 两个 `hash` 重载 |

清单中的 `entrance` 是 Java 完整类名，例如：

```xml
<algorithm-pack-attributes
    entrance="com.example.reverse_encoder.ReverseBitEncoder"
    algorithmType="encode"/>
```

哈希入口示例：

```xml
<algorithm-pack-attributes
    entrance="com.example.hash.Sha256HashAlgorithm"
    algorithmType="hash"/>
```

清单格式和 `buildpack` 的具体说明请查看 [API HTML 文档](example-extension/api.html)。

## 最小实现示例

### 编码器

```java
package com.example.reverse_encoder;

import java.util.Map;

import com.user114514.encryptor_api.ExtendEncoder;

public class ReverseBitEncoder extends ExtendEncoder {
    public ReverseBitEncoder() {
        super();
    }

    public ReverseBitEncoder(Map<String, String> options) {
        super(options);
    }

    @Override
    public byte[] encode(byte[] data) {
        byte[] output = data.clone();
        for (int i = 0; i < output.length; i++) {
            output[i] = (byte) ~output[i];
        }
        return output;
    }

    @Override
    public byte[] decode(byte[] data) {
        return encode(data);
    }
}
```

### 加密器

```java
package com.example.xor;

import java.util.Map;

import com.user114514.encryptor_api.ExtendEncryptor;

public class XorEncryptor extends ExtendEncryptor {
    public XorEncryptor() {
        super();
    }

    public XorEncryptor(Map<String, String> options) {
        super(options);
    }

    @Override
    public byte[] encrypt(byte[] data, byte[] key) {
        byte[] output = data.clone();
        for (int i = 0; i < output.length; i++) {
            output[i] ^= key[i % key.length];
        }
        return output;
    }

    @Override
    public byte[] decrypt(byte[] data, byte[] key) {
        return encrypt(data, key);
    }
}
```

### 哈希器

```java
package com.example.sha256;

import java.security.MessageDigest;
import java.util.Map;

import com.user114514.encryptor_api.ExtendHashAlgorithm;

public class Sha256Hash extends ExtendHashAlgorithm {
    public Sha256Hash() {
        super();
    }

    public Sha256Hash(Map<String, String> options) {
        super(options);
    }

    @Override
    public byte[] hash(byte[] data) throws Exception {
        return MessageDigest.getInstance("SHA-256").digest(data);
    }

    @Override
    public byte[] hash(byte[] data, byte[] salt) throws Exception {
        MessageDigest digest = MessageDigest.getInstance("SHA-256");
        digest.update(data);
        digest.update(salt);
        return digest.digest();
    }
}
```

## 相关文档

- [用户使用 Wiki](WIKI.md)
- [用户使用 HTML 文档](usage.html)
- [扩展清单与构建 API 文档](example-extension/api.html)