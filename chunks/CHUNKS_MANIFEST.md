# CHUNKS_MANIFEST · givegpt.rar · base64 分块（2 块）

**目标文件**：`givegpt.rar`，6851 字节，SHA-256 `f4293f491506d293e84a83ed19decff4569997113a35eebd8dfff16c6e167924`。
**拼法**：按 part01 → part02 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 9136 个字符的 base64 串；`base64.b64decode(...)` 后应为 6851 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `54487159bf75ebecbaf3af9f4c08ffce1af0dc88137fc2b1cb6a2a812e8517b4` | 6000 | `0bbd432e7b73a3d1df63abc1c0196cdd44818e35365d479e63f8dfb8876a2457` |
| `part02.txt` | 1136 | `313037e8e6c184d74819dcd1b78e84e1896cf572250568c9139257aa754dc672` | 851 | `8146c75f7748b76db964d119240c1c9ecad4a9f472bf446a3bbb30c9778a962f` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "54487159bf75ebecbaf3af9f4c08ffce1af0dc88137fc2b1cb6a2a812e8517b4", "decoded_bytes": 6000, "decoded_sha256": "0bbd432e7b73a3d1df63abc1c0196cdd44818e35365d479e63f8dfb8876a2457"}, {"part": "part02.txt", "chars": 1136, "text_sha256": "313037e8e6c184d74819dcd1b78e84e1896cf572250568c9139257aa754dc672", "decoded_bytes": 851, "decoded_sha256": "8146c75f7748b76db964d119240c1c9ecad4a9f472bf446a3bbb30c9778a962f"}]
```

