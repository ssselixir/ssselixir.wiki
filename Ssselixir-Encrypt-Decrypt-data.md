## 数据加密解密过程

**以AES-256-CFB为例说明数据加密过程**

在CFB加密算法中除了数据之外有两个参数是必不可少的，_KEY_, _IV_。

### 产生加密/解密KEY

在Shadowsocks中设置的密码，主要的作用就是用来产生 _KEY_

加密公式

```
MD5(password) + MD5(MD5(password) + password)
```

以密码为 "123456"为例，加密后的得到如下 _KEY_ 。

```
\xE1\n\xDC9I\xBAY\xAB\xBEV\xE0W\xF2\x0F\x88>e\xB4\xAD'\v;\x98\t\x8D%j\xB3/[\x8F\xBA
```

### 获取IV并加密数据

_IV_ 存储在客户端跟服务器首次握手时发送的数据中。

假如客户端请求服务器连接到 https://remoter.club，在客户端加密数据所用的IV为

```
\x19\xB30\xF0\x90\xC4\x03\xCD\xA7\"?|\xB5f\xE7\x1C
```

服务器与客户端建立连接后首次，收到的数据格式的数据格式如下：

```
# [IV][Encrypted data]
\x19\xB30\xF0\x90\xC4\x03\xCD\xA7\"?|\xB5f\xE7\x1C\x04}g\x04oH\xA9k\xA3\xA3\xE4I\x8B\xD4\xD0\xAA
```

将 _IV_ 从数据中取出后，剩余的数据为

```
\x04}g\x04oH\xA9k\xA3\xA3\xE4I\x8B\xD4\xD0\xAA
```

用上述的 _KEY_ 和 _IV_ 解密后得到的数据为

```
\x03\x0Cremoter.club\x01\xBB
```

该数据的第一位为 `\x03`, 所以ip类型为3,第二位为 `\x0C`(`\f`),说明所请求的地址长度为"12", 因此从第三位开始的12个字符为目的地址，
得到地址"remoter.club"，地址后的两位为目的地址的端口号 `\x01\xBB`，转换成整数之后为"443"。

在同一连接中，_IV_ 只会在于首次接收数据包时接收，其余部分均为以加密收据，对于块加密，新产生的加密数据是以其前置数据作为 _IV_ 加密而来，
因此客户端再次加密数据时所使用的IV为其前置数据的末尾16个字符，因此新的 _IV_ 为

```
\x04}g\x04oH\xA9k\xA3\xA3\xE4I\x8B\xD4\xD0\xAA
```
若加密 `if-you-like-please-give-it-a-try-ssselixir`, 得到的如下的加密数据，并发送给服务器。

```
\xED\xE0\xEE\xC6\x1Ct\x10\xF5 \x0Ep}:wD\x97\xD8\a\xBEQ\v}\xDDt?O=\xF2\x93\xDAJ!/z\xB6\xED\xCEy\xC6+\x16\x16
```

服务器接收到数据后以相反的过程取出得到 _IV_ 并对数据进行解密，因此会得到 `if-you-like-please-give-it-a-try-ssselixir`

