# うちのこLIFE 公式ボイス / Uchinoko LIFE Voice Models

個人開発のキャラクターチャットアプリ「うちのこLIFE」で使う、ブラウザ内蔵型の音声モデルです。
ボイスを探している方も、ライセンス表示付きで使えます。

Voice models for Uchinoko LIFE, a character chat app by an independent creator.
If you found this while looking for a voice, you may use it with the license notice below, under the license.

## 入っている声 / Voices

| File | Size | Voices |
| --- | --- | --- |
| `chibi-tts-mirai-int4.gguf` | about 3.0 MB (3,112,544 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, `sin`, `mirai` |
| `chibi-tts-sin-int4.gguf` | about 3.0 MB (3,110,976 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, `sin` |
| `chibi-tts-suzu-int4.gguf` | about 3.0 MB (3,101,632 bytes) | `yamato`, `mio`, `suzu` |
| `chibi-tts-prin-int4.gguf` | about 3.0 MB (3,114,112 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, `sin`, `mirai`, `prin` |

使う時は、選んだ声が入っているモデルファイルに切り替えてください。
Mirai側ファイルは `mirai` 用です（他の声はSin側で耳調整した高さで使います）。
`suzu` はすず側ファイルです。
Prin側ファイルは `prin` 用です。

Load the model file that contains the selected voice.
The Mirai file is for `mirai`; use the Sin file for the other voices, and the Suzu file for `suzu`.
The Prin file is for `prin`.

- Format: chibi-tts int4 GGUF, for browser (WASM) inference
- SHA-256 (`chibi-tts-mirai-int4.gguf`): `21b6fee3dc4088833137a8a44268ca8320fae7b56dc3ceae9c65febe8a3bfc06`
- SHA-256 (`chibi-tts-sin-int4.gguf`): `e4f5d0d7ef652bfd9e05331c66f2bf0af4cfb3566ee1e1f2b9adc63d1dfa104a`
- SHA-256 (`chibi-tts-suzu-int4.gguf`): `233929b9fee3af49a08d62dd2f9d40babd5dc889bdae90c30dedb4927ee42498`
- SHA-256 (`chibi-tts-prin-int4.gguf`): `05b313611526177276d5687f342892b588ba59ad6205d579d215c56116d03a48`
- `yamato` / `mio`: chibi-tts の元の声（文章から設計された声）
- `lowyoung`: 文章で設計した「低めで落ち着いた若い男性の声」
- `kai`: 文章で設計した「低音でクール、落ち着いていて優しさのある若い男性の声」
- `shi`: 文章で設計した「明るくチャラい若い男性の声」
- `masaki`: 文章で設計した「低音で大人の男性の声」
- `suzu`: 文章で設計した女性の声
- `sae`: 文章で設計した「クールで知的でミステリアスな女性の声」
- `fuuka`: 文章で設計した「クールで凛とした透明感のある若い女性の声」
- `sin`: 文章で設計した「真っ直ぐで芯のある少年〜青年の声」
- `mirai`: 文章で設計した「気強めでツンデレな女の子の声」
- `prin`: 文章で設計した「ぽへーっとした不思議ちゃんな、ゆるキャラ枠の声」
- いずれも実在の人の録音・模倣ではありません。
- `lowyoung`, `kai`, `shi`, `masaki`, `suzu`, `sae`, `fuuka`, `sin` and `mirai` are additional voices designed
  from text captions. They are not recordings of, and do not imitate, any real person.
- `prin` is an additional mascot-style voice designed from a text caption.
  It is not a recording of, and does not imitate, any real person.

## 使い方 / Usage

バージョンを固定して読み込んでください。ブランチ名指定は、後で中身が変わる可能性があるので使わないでください。

Load a pinned version from the CDN:

```
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.7.1/chibi-tts-mirai-int4.gguf
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.6.0/chibi-tts-sin-int4.gguf
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.6.0/chibi-tts-suzu-int4.gguf
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.9.0/chibi-tts-prin-int4.gguf
```

## 笑い・息の音 / Laugh and breath sounds

`tokens/` には、声ごとの短い笑い・吸い込み・ため息の音が入っています（チャットの読み上げで、笑い文字や「はぁ」「ふぅ」の代わりに鳴らします）。

The `tokens/` folder has short laugh, inhale and sigh sounds for each voice.

- `tokens/<voice>-laugh-00.opus` 〜 `09.opus`: 笑い / laugh (10)
- `tokens/<voice>-inhale-00.opus` 〜 `04.opus`: 吸い込み / inhale (5)
- `tokens/<voice>-sigh-00.opus` 〜 `04.opus`: ため息 / sigh (5)
- `token-manifest.json`: ファイル一覧・長さ・サイズ・SHA-256 / file list with duration, size and SHA-256
- Voices: `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, `sin`, `mirai`, `prin`
  （`yamato` は笑いの音なし。`suzu` は未収録 / no laugh sounds for `yamato`; `suzu` is not included）
- Format: Ogg Opus, mono, 24 kHz（210 files, about 0.4 MB in total）
- `prin` の笑い・吸い込み・ため息（`tokens/prin-laugh-00.opus` 〜 `09.opus`、`tokens/prin-inhale-00.opus` 〜 `04.opus`、`tokens/prin-sigh-00.opus` 〜 `04.opus`）を v1.9.0 で追加しました。
- 声のモデルと同じく、文章から設計した声で作ったもので、実在の人の録音・模倣ではありません。
  Made from the same text-designed reference voices (Irodori-TTS, MIT); not recordings of any real person.

```
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.8.0/token-manifest.json
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.8.0/tokens/mio-laugh-00.opus
```

## ライセンス表示 / License notice

使う場合は、アプリのライセンス表示欄など、利用者が見られる場所に次の表記を入れてください。そのままコピペで大丈夫です。

```
音声モデル: うちのこLIFE公式ボイス (Uchinoko LIFE Voice Models)
https://github.com/uchinoko70/voice-park
chibi-tts (Apache-2.0): https://github.com/simulacra-inc/chibi-tts
```

Please include the license notice above in your app's license screen, or another place users can see. Copy-paste is fine.

## ライセンス / License

Apache License 2.0. See `LICENSE` and `NOTICE.md`.

- chibi-tts (code and weights): Apache-2.0 — https://github.com/simulacra-inc/chibi-tts
- The additional voices were created with the chibi-tts `add-voice` flow,
  using text-designed reference voices generated with irodori-cpu (Apache-2.0) / Irodori-TTS (MIT).
  `mirai` (copy version) was derived from its text-designed reference voice by voice copying.

## 禁止事項 / Prohibited use

実在の人へのなりすまし（本人の同意なし）や、誤情報・ディープフェイクなど人を騙す音声には使わないでください。

Do not use these voices for impersonation of a real person without consent, or for deceptive audio (misinformation, deepfakes).
