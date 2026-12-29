# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，45893 字节，SHA-256 `9bb84374a10a2798908792348f8c4f6b92bbbac5ba36001b298d8758a239817d`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 61192 个字符的 base64 串；`base64.b64decode(...)` 后应为 45893 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `aeeafeb3f3614bf872a80590c3da484c8e45a985aec7795c9816b61d7e2ae16d` | 6000 | `7b9634a126ab94deb8766b5fcb0599e3dd87d551edd95780bec38e1117aa8db2` |
| `part02.txt` | 8000 | `3fa88dc88be5fd33ced396de3fcd821b16a5f1cbd1af3cb23991d29c5b2b8202` | 6000 | `ab438a080c10ef50d95ebfe4120543451682432c52195639541341473feb779d` |
| `part03.txt` | 8000 | `15b9e9819afc1e446130309da82e19d080491403d7961d2f262e1f1d812422b1` | 6000 | `999b4bb455de5cb74ffb126b6017237cae921e555441393560544d5e28eba910` |
| `part04.txt` | 8000 | `9e6f37c721a6cda6596045499e905a960538941bda7f64ba5fd2e271d8ea5dd8` | 6000 | `44f69595e7cfaa30e7d49b2e622b1c273d92a99923c9f635539805e870be1238` |
| `part05.txt` | 8000 | `0cf05d88241306a88e19a183e2fd9ed4a48a9c6b755c18c69021ba32279b25a2` | 6000 | `2c3a2ebc79d217ffc36fbdee4636561740b8e2dc0725ec8d257e44f8988bad0a` |
| `part06.txt` | 8000 | `4b117a76db46a5f6396100b4f3db2aea1f61a8e04f589795cdbf4e91187f0a81` | 6000 | `25b69144d894055670bf507ff10f4226b84e498c4e966b3af4ef084a3fdbe573` |
| `part07.txt` | 8000 | `08f47699418437c7b30bec9ef2a2774bcbcc22bf988e5c76adb6b8b547459110` | 6000 | `29d246ff98aded07bfd207cfaeb4050ce6acea4583698b22711e5407e8f1c45d` |
| `part08.txt` | 5192 | `4ea21f4e238f542ee4a8df3cad3ea6603bafc0bd2eb9b352c03d9732aa4858bd` | 3893 | `01cee8f8d8c44d690e307ef9b266dd41c7e9f4fcef3c05727a1d0b5eaa0e9dd2` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "aeeafeb3f3614bf872a80590c3da484c8e45a985aec7795c9816b61d7e2ae16d", "decoded_bytes": 6000, "decoded_sha256": "7b9634a126ab94deb8766b5fcb0599e3dd87d551edd95780bec38e1117aa8db2"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "3fa88dc88be5fd33ced396de3fcd821b16a5f1cbd1af3cb23991d29c5b2b8202", "decoded_bytes": 6000, "decoded_sha256": "ab438a080c10ef50d95ebfe4120543451682432c52195639541341473feb779d"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "15b9e9819afc1e446130309da82e19d080491403d7961d2f262e1f1d812422b1", "decoded_bytes": 6000, "decoded_sha256": "999b4bb455de5cb74ffb126b6017237cae921e555441393560544d5e28eba910"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "9e6f37c721a6cda6596045499e905a960538941bda7f64ba5fd2e271d8ea5dd8", "decoded_bytes": 6000, "decoded_sha256": "44f69595e7cfaa30e7d49b2e622b1c273d92a99923c9f635539805e870be1238"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "0cf05d88241306a88e19a183e2fd9ed4a48a9c6b755c18c69021ba32279b25a2", "decoded_bytes": 6000, "decoded_sha256": "2c3a2ebc79d217ffc36fbdee4636561740b8e2dc0725ec8d257e44f8988bad0a"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "4b117a76db46a5f6396100b4f3db2aea1f61a8e04f589795cdbf4e91187f0a81", "decoded_bytes": 6000, "decoded_sha256": "25b69144d894055670bf507ff10f4226b84e498c4e966b3af4ef084a3fdbe573"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "08f47699418437c7b30bec9ef2a2774bcbcc22bf988e5c76adb6b8b547459110", "decoded_bytes": 6000, "decoded_sha256": "29d246ff98aded07bfd207cfaeb4050ce6acea4583698b22711e5407e8f1c45d"}, {"part": "part08.txt", "chars": 5192, "text_sha256": "4ea21f4e238f542ee4a8df3cad3ea6603bafc0bd2eb9b352c03d9732aa4858bd", "decoded_bytes": 3893, "decoded_sha256": "01cee8f8d8c44d690e307ef9b266dd41c7e9f4fcef3c05727a1d0b5eaa0e9dd2"}]
```

