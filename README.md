# ios-pdf-reading

iPhoneのSafariやショートカットで作ったPDFを読むときの注意と手順をまとめたスキルです。

## 概要

- iOSが作るPDFは、フォントを埋め込まないCIDフォントを使うことがあり、poppler系の読み取りでは日本語が無言で欠落します。
- 読めない・文字が抜けるときは、文書が空だと結論づけず、PyMuPDFで読み直します。

## ファイル

- `SKILL.md` — スキル本体（症状の見分け方と読み直しの手順）
- `skill.yaml` — スキルの登録情報

## 出典とライセンス

このスキルは、nyanshiba さんの公開リポジトリ [muse-tan](https://github.com/nyanshiba/muse-tan) から採用したものです。原典のライセンスは MIT License で、このリポジトリにも MIT の表示（`LICENSE`）を付けています。

- 採用日：2026年12月4日（統括プラチナの環境へ組み込み）
- このリポジトリは、星野和寿（Kazuhisa Hoshino / kzsanpei-a11y）のGitHub蓄積の一部として公開しています。
