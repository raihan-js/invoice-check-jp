# Licences

| Part | Licence |
|---|---|
| Code in this repository | MIT (`LICENSE`) |
| Dataset (images, labels and the synthetic registry), on Hugging Face as `raihan-js/invoice-check-jp` | CC BY 4.0. Fictitious companies only; do not use it to imitate real invoices |
| LoRA adapter (Hugging Face `raihan-js/invoice-check-jp-qwen2.5-vl-3b-lora`; **not in this repository**) | Derived from Qwen2.5-VL-3B-Instruct, so it inherits the **Qwen Research License (non-commercial use only; research or evaluation)**. The adapter ships with the required notice: "Qwen is licensed under the Qwen RESEARCH LICENSE AGREEMENT, Copyright (c) Alibaba Cloud. All Rights Reserved." For commercial use, request a licence from Alibaba Cloud or retrain on a base model whose licence allows it |
| NTA qualified-invoice-issuer registry data | Public Data License 1.0 (公共データ利用規約 第1.0版). Not included or redistributed. Used under its terms: source 出典：国税庁適格請求書発行事業者公表サイト（国税庁）を加工して作成; the data was processed; the result is not presented as made by the government |

The verification code (`src/invoicecheck/`) is also packaged, with the same behaviour, as a standalone skill in the Keiri-Agent repository (`skill/jp-invoice-verifier/`); that skill contains no adapter, weights or Qwen-derived files.
