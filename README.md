# FryTyranno

![FryTyranno preview](images/preview.png)

**한국어** · [日本語](#日本語) · [English](#english)

---

## 한국어

**FryTyranno(후라이티라노)**는 태블릿으로 한 글자씩 직접 써서 만든 한국어·일본어·영어 손글씨 폰트입니다.
한글·가나·한자·라틴 문자를 한 사람의 손글씨로 담아, 세 언어를 섞어 써도 자연스럽게 어울리도록 다듬었습니다.

### 지원 글자

| 구분 | 글자 수 | 범위 |
|---|---:|---|
| 한글 | 2,780자 + 자모 52자 | KS X 1001 완성형 2,350자 전체, Adobe-KR-9 추가 글자 포함 |
| 한자 | 3,358자 | 일본 상용한자 2,136자 전체, 인명용 한자, JIS 제1수준 전체, 신문 빈출 한자 |
| 가나 | 히라가나 88자 · 가타카나 94자 | 작은 가나, 탁점·반탁점 포함 |
| 라틴 | 기본 라틴 95자 + 일부 Latin-1 | 숫자, 문장부호 포함 |
| 기호·전각 | 전각 영숫자 94자, 자주 쓰는 기호 | 「」『』・…※ 등 |

전체 6,685자 (글리프 6,686개)

### 다운로드

[Releases](../../releases) 페이지에서 최신 버전을 받으세요.

- `fonts/otf/FryTyranno-Regular.otf` — 설치용 (Windows / macOS / Linux)
- `fonts/webfonts/FryTyranno-Regular.woff2` — 웹폰트용

### 설치

- **Windows**: `.otf` 파일을 오른쪽 클릭 → **설치** (또는 모든 사용자용으로 설치)
- **macOS**: `.otf` 파일을 더블클릭 → **서체 설치**
- 이전 버전이 설치되어 있다면 먼저 삭제한 뒤 설치하세요.

### 웹에서 사용하기

```css
@font-face {
  font-family: "FryTyranno";
  src: url("FryTyranno-Regular.woff2") format("woff2");
  font-display: swap;
}
body { font-family: "FryTyranno", sans-serif; }
```

> 한자와 한글을 모두 담고 있어 woff2도 약 8MB입니다. 웹에서는 필요한 글자만 남기는 서브셋(예: `pyftsubset`)을 권장합니다.

### 라이선스

[SIL Open Font License 1.1](OFL.txt)

- 개인·상업적 용도 모두 무료로 사용할 수 있습니다. (인쇄물, 영상, 웹사이트, 앱, 게임, 로고 등)
- 폰트를 수정하거나 다른 소프트웨어와 함께 재배포할 수 있습니다.
- 폰트 파일 자체를 단독으로 판매할 수는 없습니다.
- 수정한 폰트도 같은 OFL 라이선스로 배포해야 합니다.

---

## 日本語

**FryTyranno（フライティラノ）**は、タブレットで一文字ずつ手書きして制作した、韓国語・日本語・英語対応の手書きフォントです。
ハングル・かな・漢字・ラテン文字をひとりの手書きで収録し、三つの言語を混ぜて使っても自然になじむよう調整しています。

### 収録文字

- ハングル 2,780字 + 字母 52字（KS X 1001 の 2,350字すべてを含む）
- 漢字 3,358字（常用漢字 2,136字すべて、人名用漢字、JIS第1水準すべて）
- ひらがな 88字・カタカナ 94字
- 基本ラテン文字・数字・約物、全角英数字、よく使う記号

### ダウンロード・インストール

[Releases](../../releases) から最新版をダウンロードしてください。
Windows は `.otf` を右クリック →「インストール」、macOS はダブルクリック →「フォントをインストール」。

### ライセンス

[SIL Open Font License 1.1](OFL.txt) — 個人・商用を問わず無料で使用できます。改変・再配布も可能ですが、フォント単体での販売はできません。

---

## English

**FryTyranno** is a handwritten font for Korean, Japanese and English. Every glyph was written by hand on a tablet, one character at a time,
so Hangul, kana, kanji and Latin letters all share the same hand and mix naturally in multilingual text.

### Character coverage

- Hangul: 2,780 syllables + 52 jamo (all 2,350 of KS X 1001)
- Kanji: 3,358 (all 2,136 Jōyō kanji, Jinmeiyō kanji, all of JIS Level 1)
- Hiragana 88 · Katakana 94
- Basic Latin, digits & punctuation, full-width forms, common symbols

### Download & install

Get the latest version from [Releases](../../releases).
Windows: right-click the `.otf` → **Install**. macOS: double-click → **Install Font**.

### License

[SIL Open Font License 1.1](OFL.txt) — free for personal and commercial use. You may modify and redistribute it, but you may not sell the font files by themselves.

---

## Samples

![English sample — The Great Gatsby](images/sample_en.png)

![日本語サンプル — 走れメロス](images/sample_ja.png)

![한국어 예시 — 운수 좋은 날](images/sample_ko.png)

Sample texts are in the public domain: F. Scott Fitzgerald, *The Great Gatsby* (1925) · 太宰治『走れメロス』(1940) · 현진건 「운수 좋은 날」(1924).

## Changelog

- **1.000** (2026-12-11) — First public release.

## Author

© 2026 FryTyranno — [github.com/FryTyranno](https://github.com/FryTyranno)
