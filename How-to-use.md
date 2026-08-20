# Encryptor Wiki

Encryptor 是一个支持编码、解码、加密、解密、哈希和扩展包管理的命令行工具。

本文档面向普通使用者，不介绍扩展开发流程。

- [API 与扩展包 Wiki](https://github.com/USER114514CN/JCrying/wiki/How-to-development)

## 快速开始

基本命令格式：

```text
jcrying [全局选项] <命令> [命令选项]
```

如果使用 JAR 文件运行：

```powershell
java -jar encryptor-beta-0.4.jar [全局选项] <命令> [命令选项]
```

查看帮助：

```text
jcrying --help
```

## 全局选项

| 选项  | 说明  |
| --- | --- |
| `--help`、`--usage`、`-h`、`-?` | 显示帮助信息。 |
| `--version`、`-v` | 显示版本信息。 |
| `--available-encoder`、`--supported-encoder`、`-aE` | 列出可用编码器。 |
| `--available-encryptor`、`--supported-encryptor`、`-aX` | 列出可用加密器。 |
| `--available-hash-algorithm`、`--supported-hash-algorithm`、`-aH` | 列出可用哈希算法。 |

## 输入数据

编码、解码、加密和哈希命令支持以下输入来源：

- `--text`、`-T`：文本输入
- `--hex`、`-r`：十六进制输入
- `--file`、`-f`：文件输入
- `--url`、`-u`：URL 输入

同一条命令指定多个输入来源时，优先级为：

1. 文本
2. 十六进制
3. 文件
4. URL

### 文本输入

动态文本参数至少需要 `text` 属性：

```text
jcrying encode --encoder hex --text=text=Hello
jcrying encode --encoder hex --text=text=你好 --text=encoding=UTF-8
```

未指定 `encoding` 时默认使用 UTF-8。文本包含空格时请使用引号：

```text
jcrying encode --encoder base64 "--text=text=hello world"
```

### 十六进制输入

十六进制输入会被还原为原始字节：

```text
jcrying decode --decoder hex --hex 48656c6c6f
```

### 文件和 URL 输入

```text
jcrying encode --encoder base64 --file input.bin
jcrying hash --hash-algorithm sha-256 --file input.bin
jcrying hash --hash-algorithm sha-256 --url https://example.com/data.bin
```

## 输出方式

| 选项  | 说明  |
| --- | --- |
| `--write-file`、`-w` | 将原始字节写入文件，目标文件存在时覆盖。 |
| `--hex-output`、`-A` | 将结果以十六进制文本输出到控制台。 |
| 不指定输出选项 | 将结果作为字符串打印到控制台。 |

二进制结果建议使用 `--hex-output` 或 `--write-file`，不要直接依赖控制台显示。

```text
jcrying encode --encoder base64 --text=text=Hello
jcrying hash --hash-algorithm sha-256 --text=text=Hello --hex-output
jcrying encode --encoder hex --file input.bin --write-file output.txt
```

## 编码

```text
jcrying encode [编码选项] [输入选项] [输出选项]
```

| 选项  | 说明  |
| --- | --- |
| `--encoder`、`-X` | 编码器名称，默认 `base64`。 |
| `--options`、`-O` | 编码器选项。 |
| `--streaming`、`-S` | 启用流式编码。 |
| `--streaming-buffer-size`、`--buffer-size`、`-B` | 流式缓冲区大小，默认 `4MB`。 |
| `--info`、`-I` | 显示处理统计信息。 |

### 内置编码器

| 编码器 | 可用名称 | 说明  |
| --- | --- | --- |
| 标准 Base64 | `base64`、`std-base64`、`b64` | 标准 Base64。 |
| URL Base64 | `url-base64` | URL 安全 Base64。 |
| MIME Base64 | `mime-base64` | MIME 风格 Base64。 |
| 十六进制 | `hex`、`hexadecimal` | 二进制与十六进制文本互转。 |
| 摩斯码 | `morse`、`mose`、`mos`、`morse-code` | 文本与摩斯码互转。 |
| 任意进制 | `r2` 至 `r36` | 使用指定进制编码。 |

示例：

```text
jcrying encode --encoder base64 --text=text=Hello
jcrying encode --encoder hex --text=text=Hello --hex-output
jcrying encode --encoder r16 --text=text=Hello
```

## 解码

```text
jcrying decode [解码选项] [输入选项] [输出选项]
```

| 选项  | 说明  |
| --- | --- |
| `--decoder`、`-X` | 解码器名称，默认 `base64`。 |
| `--options`、`-O` | 解码器选项。 |
| `--streaming`、`-S` | 启用流式解码。 |
| `--streaming-buffer-size`、`--buffer-size`、`-B` | 流式缓冲区大小，默认 `4MB`。 |
| `--info`、`-I` | 显示处理统计信息。 |

示例：

```text
jcrying decode --decoder base64 --text=text=SGVsbG8=
jcrying decode --decoder hex --text=text=48656c6c6f
jcrying decode --decoder base64 --file encoded.txt --write-file decoded.bin
```

## 加密

```text
jcrying encrypt [加密选项] [输入选项] [密钥选项] [输出选项]
```

| 选项  | 说明  |
| --- | --- |
| `--encryptor`、`-X` | 加密器名称，默认 `xor`。 |
| `--key-text`、`-kT` | 文本密钥，使用 `text` 和可选 `encoding` 属性。 |
| `--key-hex`、`-kH` | 十六进制密钥。 |
| `--key-file`、`-kF` | 从文件读取密钥。 |
| `--options`、`-O` | 加密器选项。 |
| `--streaming`、`-S` | 启用流式加密。 |
| `--streaming-buffer-size`、`--buffer-size`、`-B` | 流式缓冲区大小，默认 `4MB`。 |
| `--info`、`-I` | 显示处理统计信息。 |

### 内置加密器

| 加密器 | 可用名称 | 说明  |
| --- | --- | --- |
| XOR | `xor` | 循环使用密钥字节与数据异或。 |
| AES-GCM | `aes`、`aes-gcm`、`std-aes`、`std-aes-gcm` | 认证加密。 |
| DES | `des` | DES 加密。 |
| DESede | `desede` | Triple DES 加密。 |
| Blowfish | `blowfish` | Blowfish 加密。 |
| RC2 | `rc2` | RC2 加密。 |

示例：

```text
jcrying encrypt --encryptor xor --text=text=Hello --key-text=text=secret --hex-output
```

使用十六进制密钥和文件：

```text
jcrying encrypt --encryptor aes-gcm \
  --file input.bin \
  --key-hex 00112233445566778899aabbccddeeff \
  --write-file encrypted.bin
```

## 解密

```text
jcrying decrypt [解密选项] [输入选项] [密钥选项] [输出选项]
```

解密使用与加密相同的输入、密钥和流式参数：

| 选项  | 说明  |
| --- | --- |
| `--decryptor`、`-X` | 解密器名称。 |
| `--key-text`、`-kT` | 文本密钥。 |
| `--key-hex`、`-kH` | 十六进制密钥。 |
| `--key-file`、`-kF` | 从文件读取密钥。 |
| `--streaming`、`-S` | 启用流式解密。 |
| `--streaming-buffer-size`、`--buffer-size`、`-B` | 流式缓冲区大小，默认 `4MB`。 |
| `--info`、`-I` | 显示处理统计信息。 |

示例：

```text
jcrying decrypt --decryptor xor \
  --file encrypted.bin \
  --key-text=text=secret \
  --write-file decrypted.txt
```

解密时算法名称和密钥必须与加密时匹配。

## 哈希

哈希是单向摘要操作，没有通常意义上的解哈希命令：

```text
jcrying hash [哈希选项] [输入选项] [盐值选项] [输出选项]
```

| 选项  | 说明  |
| --- | --- |
| `--hash-algorithm`、`-X` | 哈希算法名称，必填。 |
| `--salt-text`、`-sT` | 文本盐值。 |
| `--salt-hex`、`-sH` | 十六进制盐值。 |
| `--salt-file`、`-sF` | 从文件读取盐值。 |
| `--options`、`-O` | 哈希算法选项。 |
| `--streaming`、`-S` | 启用流式哈希。 |
| `--streaming-buffer-size`、`--buffer-size`、`-B` | 流式缓冲区大小，默认 `4MB`。 |
| `--info`、`-I` | 显示处理统计信息。 |

### 内置哈希算法

| 名称  | 说明  |
| --- | --- |
| `sha-256` | 无盐时计算 SHA-256；带盐时使用当前实现的 HMAC-SHA256 路径。 |
| `hmac-sha-256` | 无盐时计算 SHA-256；带盐时将盐作为 HMAC-SHA256 密钥。 |
| `sha-256-simplesalt` | 数据后追加盐值，再计算 SHA-256。 |

示例：

```text
jcrying hash --hash-algorithm sha-256 \
  --text=text=Hello \
  --hex-output

jcrying hash --hash-algorithm hmac-sha-256 \
  --file input.bin \
  --salt-text=text=secret \
  --hex-output

jcrying hash --hash-algorithm sha-256 \
  --file large.bin \
  --streaming \
  --buffer-size 8MB \
  --write-file digest.bin
```

哈希扩展包安装后也可以通过算法名称调用。扩展包构建和 `buildpack` 说明请参阅 [关于 API 的 Wiki](https://github.com/USER114514CN/JCrying/wiki/How-to-development)。

## 扩展包管理

```text
jcrying packmgr [选项]
```

| 选项  | 说明  |
| --- | --- |
| `--install`、`-i` URL | 从 URL 安装扩展包。 |
| `--uninstall`、`-u` 包 ID | 按包 ID 卸载扩展包。 |
| `--source`、`-s` 包 ID | 显示扩展包安装位置。 |
| `--info`、`--info-notinstalled`、`-I` URL | 查看远程扩展包清单，不安装。 |
| `--infoi`、`--info-installed`、`-M` 包 ID | 查看已安装扩展包清单。 |
| `--list`、`-l` | 列出已安装扩展包。 |
| `--global`、`--everyone`、`-g` | 对所有用户可访问的公共扩展包执行操作。 |

示例：

```text
jcrying packmgr --list
jcrying packmgr --install https://example.com/demo.jcp
jcrying packmgr --info https://example.com/demo.jcp
jcrying packmgr --info-installed demo-reversebit-encoder
jcrying packmgr --source demo-reversebit-encoder
jcrying packmgr --uninstall demo-reversebit-encoder
```

不加 `--global` 时，操作只针对当前用户。

## 流式处理

流式模式适合大文件，可以避免先将整个输入读入内存：

```text
jcrying encode --encoder base64 --file large.bin \
  --streaming --buffer-size 8MB --write-file encoded.txt

jcrying encrypt --encryptor xor --file large.bin \
  --key-text=text=secret \
  --streaming --write-file encrypted.bin

jcrying hash --hash-algorithm sha-256 --file large.bin \
  --streaming --buffer-size 8MB --hex-output
```

只有支持流式处理的算法才能使用 `--streaming`。

## 动态参数

动态参数使用 `名称=值` 格式：

```text
--text=text=hello
--text=text=你好 --text=encoding=UTF-8
--key-text=text=secret
--salt-text=text=pepper --salt-text=encoding=UTF-8
--options=option=value
```

缺少必须的 `text` 属性会导致参数错误。

## 常见问题

### 输出乱码

编码、加密和哈希结果都是字节。使用 `--hex-output` 查看十六进制结果，或使用 `--write-file` 保存原始字节。

### 找不到文件

检查当前工作目录和文件路径。相对路径相对于启动程序时的当前目录，不一定相对于 JAR 所在目录。

### 未知算法

使用以下选项查看当前可用名称：

```text
jcrying --available-encoder
jcrying --available-encryptor
jcrying --available-hash-algorithm
```

扩展算法还需要确认扩展包已安装、清单入口正确并且算法类型匹配。

### 扩展包安装失败

确认 URL 可访问，文件是合法的 `.jcp` 包，并使用以下命令查看清单：

```text
jcrying packmgr --info https://example.com/demo.jcp
```

扩展包构建和 `buildpack` 说明请参阅 [关于 API 的 Wiki](https://github.com/USER114514CN/JCrying/wiki/How-to-development)。

### 流式处理失败

确认算法支持流式处理，并检查 `--buffer-size` 是否为有效的存储大小，例如 `1MB` 或 `8MB`。

## 退出状态

| 状态码 | 含义  |
| --- | --- |
| `0x00` | 成功。 |
| `0x01` | 未分类异常。 |
| `0x02` | 安全风险或参数状态错误。 |
| `0x03` | XML 或清单解析错误。 |
| `0x04` | 清单非法或输入状态错误。 |
| `0x05` | 扩展包损坏或提取失败。 |
| `0x06` | 扩展包未安装。 |
| `0x07` | 输入输出错误。 |

命令帮助以当前程序版本的实际输出为准。