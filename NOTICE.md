# NOTICE

Uchinoko LIFE Voice Models
音声モデル: うちのこLIFE公式ボイス (Uchinoko LIFE Voice Models)

This repository distributes chibi-tts voice model files.
`chibi-tts-mirai-int4.gguf` contains the voices `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, `sin`, and `mirai`.
`chibi-tts-sin-int4.gguf` contains the voices `yamato`, `mio`, `lowyoung`, `kai`, `shi`, `masaki`, `sae`, `fuuka`, and `sin`.
`chibi-tts-suzu-int4.gguf` contains the voices `yamato`, `mio`, and `suzu`.
The Mirai, Sin and Suzu files were made separately; use the file that contains the selected voice.

When redistributing or using these models in an app, keep this NOTICE
and include the following credit where users can see it
(for example, in a license or credits screen):

```
音声モデル: うちのこLIFE公式ボイス (Uchinoko LIFE Voice Models)
https://github.com/uchinoko70/voice-park
chibi-tts (Apache-2.0): https://github.com/simulacra-inc/chibi-tts
```

- chibi-tts is licensed under the Apache License, Version 2.0.
  Source: https://github.com/simulacra-inc/chibi-tts
  Model: https://huggingface.co/simulacra-inc/chibi-tts
- `yamato` and `mio` are text-designed voices from chibi-tts.
- `lowyoung`, `kai`, `shi`, `masaki`, `suzu`, `sae`, `fuuka`, `sin`, and `mirai` are additional voices
  designed from text captions for Uchinoko LIFE. They are not recordings
  of, and do not imitate, any real person. They were created with the
  chibi-tts `add-voice` flow, using text-designed reference voices
  generated with irodori-cpu (Apache-2.0) / Irodori-TTS (MIT).
  `mirai` (copy version) was derived from its text-designed reference voice by voice copying.

- The laugh, inhale and sigh sounds in `tokens/` were cut from reference clips of the
  same text-designed voices generated with Irodori-TTS (MIT). They are not recordings
  of, and do not imitate, any real person.

These files are distributed under the Apache License, Version 2.0.
See the `LICENSE` file in this repository for the full text.

Do not use these voices for impersonation of a real person without
consent, or for deceptive audio (misinformation, deepfakes).
