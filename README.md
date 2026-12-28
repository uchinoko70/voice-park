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
| `chibi-tts-fuuka-int4.gguf` | about 3.0 MB (3,109,440 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka` |
| `chibi-tts-sae-int4.gguf` | about 3.0 MB (3,107,872 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae` |
| `chibi-tts-masaki-int4.gguf` | about 3.0 MB (3,106,336 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki` |
| `chibi-tts-suzu-int4.gguf` | about 3.0 MB (3,101,632 bytes) | `yamato`, `mio`, `suzu` |
| `chibi-tts-shi-int4.gguf` | about 3.0 MB (3,104,768 bytes) | `yamato`, `mio`, `lowyoung`, `kai`, `shi` |
| `chibi-tts-kai-int4.gguf` | about 3.0 MB (3,103,200 bytes) | `yamato`, `mio`, `lowyoung`, `kai` |
| `chibi-tts-lowyoung-int4.gguf` | about 3.0 MB (3,101,632 bytes) | `yamato`, `mio`, `lowyoung` |

注意: `chibi-tts-mirai-int4.gguf` と `chibi-tts-suzu-int4.gguf` は別々に学習したモデルです。
Mirai側に `suzu` は入っておらず、すず側に `lowyoung` / `kai` / `shi` / `masaki` / `sae` / `fuuka` / `sin` / `mirai` は入っていません。
使う時は、選んだ声に応じてモデルファイルを切り替えてください
（`yamato` / `mio` / `lowyoung` / `kai` / `shi` / `masaki` / `sae` / `fuuka` / `sin` / `mirai` はMirai側、`suzu` はすず側）。
今後の声も、別モデルファイルのまま声ごとに切り替える形で追加していきます。

Note: the Mirai and Suzu files were trained separately. Load the model file
that contains the selected voice: Mirai file for `yamato` / `mio` /
`lowyoung` / `kai` / `shi` / `masaki` / `sae` / `fuuka` / `sin` / `mirai`, Suzu file for `suzu`.
Future voices will be added the same way, as separate model files.

- Format: chibi-tts int4 GGUF, for browser (WASM) inference
- SHA-256 (`chibi-tts-mirai-int4.gguf`): `6bb9d13260e5ff85dab3bd69d9c17d6d3fa3078de88f154b25a74b4fee507abf`
- SHA-256 (`chibi-tts-sin-int4.gguf`): `e4f5d0d7ef652bfd9e05331c66f2bf0af4cfb3566ee1e1f2b9adc63d1dfa104a`
- SHA-256 (`chibi-tts-fuuka-int4.gguf`): `39e009372f7cd9118b6667a17aaa5971be2e1bbb4411e60cf7468811472cc4d1`
- SHA-256 (`chibi-tts-sae-int4.gguf`): `c09c383d46053d6210d2a29b956a4c299b31ffeba0bc316e82c85345bfe9075f`
- SHA-256 (`chibi-tts-masaki-int4.gguf`): `04d62bdb928cc35efa1429f202517bc18e294f4a34465e70840c1796f9deea27`
- SHA-256 (`chibi-tts-suzu-int4.gguf`): `233929b9fee3af49a08d62dd2f9d40babd5dc889bdae90c30dedb4927ee42498`
- SHA-256 (`chibi-tts-shi-int4.gguf`): `7302f28ca83195f5a592b7d7b9e3af2f08fc2d58405458f4ab3652f0ced84987`
- SHA-256 (`chibi-tts-kai-int4.gguf`): `53ca59431b4370e97969627689ff048317fdcb2b40891b392b4f4f37f2b5054e`
- SHA-256 (`chibi-tts-lowyoung-int4.gguf`): `7a86f621829f3b26bc99ddecc53d375c545fbef23b44eb63b404ca16b925df28`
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
- いずれも実在の人の録音・模倣ではありません。
- `lowyoung`, `kai`, `shi`, `masaki`, `suzu`, `sae`, `fuuka`, `sin` and `mirai` are additional voices designed
  from text captions. They are not recordings of, and do not imitate, any real person.

## 使い方 / Usage

バージョンを固定して読み込んでください。ブランチ名指定は、後で中身が変わる可能性があるので使わないでください。

Load a pinned version from the CDN:

```
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.7.0/chibi-tts-mirai-int4.gguf
https://cdn.jsdelivr.net/gh/uchinoko70/voice-park@v1.7.0/chibi-tts-suzu-int4.gguf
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

## 禁止事項 / Prohibited use

実在の人へのなりすまし（本人の同意なし）や、誤情報・ディープフェイクなど人を騙す音声には使わないでください。

Do not use these voices for impersonation of a real person without consent, or for deceptive audio (misinformation, deepfakes).
