# うちのこLIFE 公式ボイス / Uchinoko LIFE Voice Models

個人開発のキャラクターチャットアプリ「うちのこLIFE」で使う、ブラウザ内蔵型の音声モデルです。
ボイスを探している方も、クレジット表記付きで使えます。

Voice models for Uchinoko LIFE, a character chat app by an independent creator.
If you found this while looking for a voice, you may use it with credit, under the license below.

## 入っている声 / Voices

| File | Size | Voices |
| --- | --- | --- |
| `chibi-tts-shi-int4.gguf` | about 3.0 MB (3,104,768 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi` |
| `chibi-tts-kai-int4.gguf` | about 3.0 MB (3,103,200 bytes) | `yamato`, `mio`, `lowyoung`, `kai` |
| `chibi-tts-lowyoung-int4.gguf` | about 3.0 MB (3,101,632 bytes) | `yamato`, `mio`, `lowyoung` |

- Format: chibi-tts int4 GGUF, for browser (WASM) inference
- SHA-256 (`chibi-tts-shi-int4.gguf`): `7302f28ca83195f5a592b7d7b9e3af2f08fc2d58405458f4ab3652f0ced84987`
- SHA-256 (`chibi-tts-kai-int4.gguf`): `53ca59431b4370e97969627689ff048317fdcb2b40891b392b4f4f37f2b5054e`
- SHA-256 (`chibi-tts-lowyoung-int4.gguf`): `7a86f621829f3b26bc99ddecc53d375c545fbef23b44eb63b404ca16b925df28`
- `yamato` / `mio`: chibi-tts の元の声（文章から設計された声）
- `lowyoung`: うちのこLIFE向けに追加した声。文章で設計した「低めで落ち着いた若い男性の声」で、実在の人の録音・模倣ではありません。
- `kai`: うちのこLIFE向けに追加した声。文章で設計した「低音でクール、落ち着いていて優しさのある若い男性の声」で、実在の人の録音・模倣ではありません。
- `shi`: うちのこLIFE向けに追加した声。文章で設計した「明るくチャラい若い男性の声」で、実在の人の録音・模倣ではありません。
- `lowyoung`, `kai` and `shi` are additional voices designed from text captions. They are not recordings of, and do not imitate, any real person.

## 使い方 / Usage

バージョンを固定して読み込んでください。ブランチ名指定は、後で中身が変わる可能性があるので使わないでください。

Load a pinned version from the CDN:

```
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.2.0/chibi-tts-shi-int4.gguf
```

## クレジット表記 / Credit

使う場合は、アプリのライセンス欄・クレジット欄など、利用者が見られる場所に次の表記を入れてください。そのままコピペで大丈夫です。

```
音声モデル: うちのこLIFE公式ボイス (Uchinoko LIFE Voice Models)
https://github.com/uchinoko70/voice-park
chibi-tts (Apache-2.0): https://github.com/simulacra-inc/chibi-tts
```

Please include the credit above in your app's license / credits screen, or another place users can see. Copy-paste is fine.

## ライセンス / License

Apache License 2.0. See `LICENSE` and `NOTICE.md`.

- chibi-tts (code and weights): Apache-2.0 — https://github.com/simulacra-inc/chibi-tts
- The additional voices `lowyoung`, `kai` and `shi` were created with the chibi-tts `add-voice` flow, using text-designed reference voices generated with irodori-cpu (Apache-2.0) / Irodori-TTS (MIT).

## 禁止事項 / Prohibited use

実在の人へのなりすまし（本人の同意なし）や、誤情報・ディープフェイクなど人を騙す音声には使わないでください。

Do not use these voices for impersonation of a real person without consent, or for deceptive audio (misinformation, deepfakes).
