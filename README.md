# Sprachpakete für XO Mail

Sprachmodelle für das E-Mail-Programm XO Mail: Übersetzung Deutsch ↔ Englisch (Release `v1.0.0`) und Spracherkennung zum Diktieren (Release `whisper-v1.0.0`). Gerechnet wird vollständig auf dem eigenen Gerät; es werden weder E-Mail-Inhalte noch Tonaufnahmen übertragen.

XO Mail lädt ein Paket auf Wunsch des Nutzers aus dem [Release](https://github.com/WP-Konzept/xo-mail-sprachpakete/releases) dieses Repositorys und übernimmt es nur, wenn die SHA-256-Prüfsumme stimmt.

## Übersetzung: Modelle, Urheber und Lizenzen

Urheber beider Modelle: **Helsinki-NLP**, Language Technology Research Group, University of Helsinki.

| Paket | Richtung | Originalmodell | Lizenz |
|---|---|---|---|
| `opus-mt-de-en.zip` | Deutsch → Englisch | [Helsinki-NLP/opus-mt-de-en](https://huggingface.co/Helsinki-NLP/opus-mt-de-en) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) ([Text](LICENSE-opus-mt-de-en.txt)) |
| `opus-mt-en-de.zip` | Englisch → Deutsch | [Helsinki-NLP/opus-mt-en-de](https://huggingface.co/Helsinki-NLP/opus-mt-en-de) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) ([Text](LICENSE-opus-mt-en-de.txt)) |

Die Modelle wurden **bearbeitet** (siehe unten). Helsinki-NLP ist an XO Mail nicht beteiligt und hat die Bearbeitung nicht geprüft.

## Übersetzung: Umwandlung

1. Ausgangspunkt sind die Originaldateien von Helsinki-NLP auf huggingface.co, festgelegt auf diese Fassungen:
   - `opus-mt-de-en`: Commit `1a922f3b32a8e809e17a47d4b32142d8105924e5`, `pytorch_model.bin` mit SHA-256 `e743c3070f61f477cb62fe95ef2c9be2e77f3e488cb6b8030ff8a19e8295c87d`
   - `opus-mt-en-de`: Commit `6183067f769a302e3861815543b9f312c71b0ca4`, `pytorch_model.bin` mit SHA-256 `da068344b1b0c20e6d4a8f77f48e06646b90d679029006b18579e68977206bdd`
2. Die Gewichte wurden aus dem PyTorch-Format in das ONNX-Format übertragen (Opset 17), getrennt in Encoder und Decoder.
3. Die Gewichte der Matrixprodukte und Einbettungen wurden auf 8 Bit verkleinert. Dadurch können Übersetzungen leicht vom Original abweichen.
4. `source.spm`, `vocab.json` und `config.json` sind unverändert übernommen.

## Inhalt eines Pakets

`encoder_model_quantized.onnx`, `decoder_model_merged_quantized.onnx`, `source.spm`, `vocab.json`, `config.json`, dazu `LICENSE.txt` und `NAMENSNENNUNG.txt`.

Die Prüfsummen (SHA-256) stehen in den Notizen des jeweiligen Releases.

## Spracherkennung: Modelle, Urheber und Lizenzen

Urheber der Modelle: **OpenAI** (Whisper). Umwandlung in das ggml-Format: Projekt [whisper.cpp](https://github.com/ggml-org/whisper.cpp). Lizenz von beidem: MIT ([Text](LICENSE-whisper.txt)).

| Datei | Originalmodell | Größe |
|---|---|---|
| `ggml-large-v3-turbo-q5_0.bin` | [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | 574 MB |
| `ggml-small-q8_0.bin` | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | 264 MB |

Die Dateien sind **unverändert** aus [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) übernommen, Commit `5359861c739e955e79d9a303bcbc70fb988958b1`. OpenAI und das Projekt whisper.cpp sind an XO Mail nicht beteiligt.

## English summary

German ↔ English translation models for the XO Mail email client. Original models by Helsinki-NLP (University of Helsinki), converted from PyTorch to ONNX and quantized to 8 bit. `opus-mt-de-en` is licensed under Apache-2.0, `opus-mt-en-de` under CC-BY-4.0.

The release `whisper-v1.0.0` contains two Whisper speech recognition models by OpenAI in ggml format, copied unchanged from the whisper.cpp project (both MIT).
