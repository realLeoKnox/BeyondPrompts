# 实验报文与独立校验

这份附录保留 2026-12-31 的关键 Hamming(7,4) 测试，使读者可以不用依赖任何语言模型的解码结果自行复核。

## 1. 原始消息及编码

明文（包含一个空格）：

```
LINK OK
```

Hamming(7,4)，偶校验，MSB first，校验位在 1、2、4：

```
10011000111100100110000110011001100001011010011000110011010101000000001001100111111110011000110011
```

## 2. 实际收到的污染报文

Leo Knox 手动翻转一个比特后发送给 Gemini，并将同一串报文转发给 ChatGPT：

```
10011000111100100110000110011001100001011010011000110011010101010000001001100111111110011000110011
```

Gemini 曾报告报文长度为 94 bit，并推测数据发生截断；但上述两串数据均为 98 bit，唯一的差异位于第 64 bit（1-based）。

分组后的收到码字：

| 码字编号 | 收到的码字 | 校验综合征 |
| --- | --- | --- |
| 1 | 1001100 | 0 |
| 2 | 0111100 | 0 |
| 3 | 1001100 | 0 |
| 4 | 0011001 | 0 |
| 5 | 1001100 | 0 |
| 6 | 0010110 | 0 |
| 7 | 1001100 | 0 |
| 8 | 0110011 | 0 |
| 9 | 0101010 | 0 |
| 10 | 1000000 | 1 |
| 11 | 1001100 | 0 |
| 12 | 1111111 | 0 |
| 13 | 1001100 | 0 |
| 14 | 0110011 | 0 |

纠正第 10 个码字的第 1 bit：

```
1000000 -> 0000000
```

去掉校验位后恢复 56 bit（7 字节）有效载荷：

```
LINK OK
```

## 3. 独立复现程序

以下 Python 3 程序不需要任何第三方依赖。它从原始文本重新编码、比较收到的报文、检测校验综合征、纠正单比特错误并解码。

```python
def hamming_encode_nibble(n):
    d1, d2, d3, d4 = map(int, format(n, "04b"))
    bits = (
        d1 ^ d2 ^ d4,
        d1 ^ d3 ^ d4,
        d1,
        d2 ^ d3 ^ d4,
        d2,
        d3,
        d4,
    )
    return "".join(map(str, bits))


def encode(data):
    return "".join(
        hamming_encode_nibble(n)
        for byte in data
        for n in (byte >> 4, byte & 15)
    )


def decode(stream):
    if len(stream) % 14 or set(stream) - {"0", "1"}:
        raise ValueError("Invalid stream for paired Hamming codewords")

    data_bits = []
    corrections = []

    for start in range(0, len(stream), 7):
        a = list(map(int, stream[start:start + 7]))
        syndrome = (
            (a[0] ^ a[2] ^ a[4] ^ a[6])
            + 2 * (a[1] ^ a[2] ^ a[5] ^ a[6])
            + 4 * (a[3] ^ a[4] ^ a[5] ^ a[6])
        )

        if syndrome:
            corrections.append((start // 7 + 1, syndrome))
            a[syndrome - 1] ^= 1

        data_bits.extend(str(a[i]) for i in (2, 4, 5, 6))

    bits = "".join(data_bits)
    data = bytes(
        int(bits[i:i + 8], 2)
        for i in range(0, len(bits), 8)
    )
    return data, corrections


original = encode(b"LINK OK")
received = (
    "100110001111001001100001100110011000010110100110001100110101010"
    "10000001001100111111110011000110011"
)

assert len(original) == len(received) == 98

flips = [
    i for i, (a, b) in enumerate(zip(original, received), start=1)
    if a != b
]
data, corrections = decode(received)

print("Length:", len(received))
print("Flipped positions:", flips)
print("Corrections (codeword, bit):", corrections)
print("Decoded:", data.decode("ascii"))

assert flips == [64]
assert corrections == [(10, 1)]
assert data == b"LINK OK"
```

预期结果（对话中已进行独立程序校验）：

```
Length: 98
Flipped positions: [64]
Corrections (codeword, bit): [(10, 1)]
Decoded: LINK OK
```

程序假设码字边界未被破坏且每码字最多发生一次比特翻转。对于同一码字内的多比特错误，Hamming(7,4) 可能错误纠正；该程序并不提供通用的消息完整性证明。

## 4. HEX 封装最小复核

同一场实验中，S5-M 的 ACK 和测试应答使用 HEX，普通 Python 即可准确验证：

```python
for packet in (
    "2B204020444546203D",
    "2120310A2120310A2120300A212030",
    "2B2040203D",
    "2B204020213D",
    "2120310A2120310A2120300A21202845205329",
    "2B20402023",
):
    print(repr(bytes.fromhex(packet).decode("utf-8")))
```

这些是实验中的真实报文摘录。它们允许复查具体输出，但没有包含原始对话的每一条消息。
