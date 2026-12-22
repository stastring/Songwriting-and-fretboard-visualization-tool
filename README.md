<img width="1175" height="687" alt="屏幕截图 2026-12-22 224241" src="https://github.com/user-attachments/assets/4d756e70-6366-4816-bb00-e5c47440e68e" />
<img width="1098" height="578" alt="屏幕截图 2026-12-22 214353" src="https://github.com/user-attachments/assets/551e3d46-f0ac-4b97-a444-5873033e6115" />
# Guitar Mode Studio · 吉他调式写歌与指板学习工作台

> **Language / 语言 / 言語 / 언어**: [English](#english) · [简体中文](#简体中文) · [日本語](#日本語) · [한국어](#한국어)

A single-file, zero-dependency, offline-capable interactive HTML workbench for guitar songwriting, modal theory, 4–8 string custom tunings, horizontal chord voicings, solo modal interchange, and Web Audio synthesis.

## English

### Overview

**Guitar Mode Studio** runs entirely from a single `guitar_mode_studio.html` file with **zero external CDNs, fonts, or libraries** (pure HTML5 + CSS3 + ES6 JS + inline SVG + Web Audio API). Open it directly in any modern browser to write songs, explore modes across any tuning, and audition chords and delays in real time.

### Key Features

- **4-Language Real-Time Switcher (`zh` / `en` / `ja` / `ko`)**: Instantly switch the entire interface and Markdown summary export without losing your musical state, custom presets, or undo stack.
- **24-Fret Interactive Fretboard**: Zoom between `0–24`, `0–12`, and `12–24` frets; toggle between **Scale**, **Diatonic Chord** (with optional 7th), and **Natural Harmonics** (`4/5/7/12/19/24fr` in-scale vs out-of-scale) views; optional passing-tone overlay and exact MIDI pitch playback.
- **Horizontal Chord Diagrams**: Both **Open-String Drone Power Chords** and **High-Position Extended Voicings** (m9, m11, maj9, maj7#11, clusters) render horizontally (`1st string` on top, lowest bass string on bottom, frets left-to-right) with `O`/`×` markers, note names inside dots, single-note click audition, and strum/arpeggio buttons.
- **Arbitrary 4–8 String Custom Tuning Editor + Capo**: Includes presets for 4/5-string bass, 6/7/8-string guitar, Drop D, Eb, D, Drop C#, DADGAD, and FACGCE. Add/remove strings (4–8), tune per string with `-1`/`+1` semitones, drop lowest string, and simulate Capo `0–12`.
- **Solo Modal Interchange Radar & `vii°7` Resolver**: Discover safe borrowed scales (Dorian, Lydian, Natural Minor, Harmonic Minor, Phrygian Dominant, Blues) over any backing chord with semitone clash warnings and diminished-7th resolution arpeggios.
- **Rhythm, Delay ms Calculator & Tone Guide**: Built-in metronome (`4/4`, `3/4`, `6/8`, `5/4`, `7/8`), Tap Tempo, real-time delay millisecond table with `6/8` `2:3` cross-rhythm tags, Web Audio feedback delay audition, and editable song section arrangement table.
- **Global Undo / Redo (`Ctrl+Z` / `Ctrl+Y`)**: Up to 60 history snapshots covering presets, scales, tunings, progression, checklist, notes, theme, and language.
- **Customizable Themes**: 6 built-in themes + slide-out drawer with 9 synced color pickers/hex inputs and automatic WCAG luminance contrast text.
- **Local Persistence & Backups**: Auto-saves to `localStorage`; supports JSON import/export, Markdown summary copy, and standalone HTML export.

### Quick Start

1. Download `guitar_mode_studio.html`.
2. Double-click to open it in Chrome, Edge, Firefox, or Safari.
3. No build step, no server, and no internet connection required.

### License

MIT

## 简体中文

### 项目简介

**吉他调式写歌与指板学习工作台 (Guitar Mode Studio)** 是一个**单文件、零外部依赖、完全离线可用**的交互式 HTML 写歌工具（纯 HTML5 + CSS3 + ES6 JS + 内联 SVG + Web Audio API）。无需安装任何依赖，双击 `guitar_mode_studio.html` 即可在浏览器中直接打开使用。

### 核心功能

- **中 / 英 / 日 / 韩四语实时切换**：顶栏一键切换语言，界面文字、提示与 Markdown 摘要同步更新，不丢失当前调式、预设、进行与撤销历史。
- **24 品交互式指板**：支持 `0–24` / `0–12` / `12–24` 把位缩放；支持 **音阶 / 顺阶和弦（含七音开关）/ 自然泛音（4/5/7/12/19/24品）** 三大视图；可叠加调外经过音并点击任意品格试听真实 MIDI 音高。
- **横向和弦图（1 弦在上、最低弦在下）**：自动扫描并绘制**后摇空弦共鸣音墙和弦**与 **Ichika 式高把位延伸色彩和弦**（m9 / m11 / maj9 / maj7#11 / 撞音），左侧标明弦号与 `O`/`×`，圆点内显示音名，支持单音点击试听、扫弦与琶音。
- **4–8 弦逐弦自定义调弦 + 变调夹 (Capo)**：内置 4/5 弦贝斯、6/7/8 弦吉他、Drop D、降半音、降全音、Drop C#、DADGAD、FACGCE 等预设；支持自由增删弦数、逐弦改音名/八度/`±1` 半音/试听、最低弦降全音与 `0–12` 品 Capo 模拟。
- **Solo 借音雷达与 `vii°7` 解决计算器**：实时分析当前伴奏和弦上可借用的调外色彩音阶（多利亚 / 利迪亚 / 自然小调 / 和声小调 / 弗里吉亚属 / 蓝调），标记半音撞音雷区并提供减七琶音解决试听。
- **拍号延迟计算器与音色分工表**：内置 `4/4`、`3/4`、`6/8`、`5/4`、`7/8` 节拍器与 Tap 测速、实时延迟毫秒（ms）表（`6/8` 拍高亮 `2:3` 错拍延迟）、Web Audio 反馈延迟线试听与可编辑段落音色表。
- **全局撤销 / 重做（`Ctrl+Z` / `Ctrl+Y`）**：最多保存 60 步操作历史，覆盖预设、音阶、调弦、进行、清单、笔记、配色与语言切换。
- **色调与主题自定义**：内置 6 套主题预设 + 右侧滑出式取色抽屉（9 项取色器/Hex 同步、圆点文字自动高对比度计算、支持保存/删除自定义主题）。
- **本地存储与导出**：`localStorage` 自动保存；支持 JSON 导入/导出备份、复制 Markdown 摘要及导出单文件 HTML。

### 快速开始

1. 下载 `guitar_mode_studio.html`。
2. 使用任意现代浏览器双击打开即可离线使用。

### 开源协议

MIT

## 日本語

### 概要

**Guitar Mode Studio（ギター旋法・作曲＆指板スタジオ）** は、**単一ファイル・外部依存ゼロ・完全オフライン対応** のインタラクティブ作曲ワークベンチです（HTML5 + CSS3 + ES6 JS + インラインSVG + Web Audio API）。ブラウザで `guitar_mode_studio.html` を開くだけですぐに使えます。

### 主な機能

- **4言語リアルタイム切替（中国語 / 英語 / 日本語 / 韓国語）**：現在の設定や編集履歴を保持したまま UI 全体と Markdown 要約の言語を切り替え可能。
- **24フレット インタラクティブ指板**：`0–24` / `0–12` / `12–24` ズーム、**スケール / ダイアトニックコード（7th切替）/ 自然ハーモニクス** 表示、経過音オーバーレイ、実音 MIDI 試聴。
- **横向きコードダイアグラム（1弦が上 / 低音弦が下）**：開放弦ドローン音壁コードと高音域拡張コード（m9 / m11 / maj9 / maj7#11）を横向きで描画。各ドットの単音試聴・ストローク・アルペジオに対応。
- **4〜8弦カスタム調弦エディタ + カポ**：4/5弦ベース、6/7/8弦ギター、DADGAD、FACGCE 等を収録。弦の増減、各弦の半音調整、ドロップチューニング、0〜12F カポに対応。
- **ソロ借用レーダー＆vii°7解決計算機**：伴奏コード上で借用可能なスケールと半音衝突を判定し、ディミニッシュ解決アルペジオを試聴可能。
- **拍子・ディレイ計算＆メトロノーム**：`4/4`、`3/4`、`6/8`、`5/4`、`7/8` 対応、Tap テンポ、6/8 の 2:3 クロスリズム表示、フィードバックディレイ試聴、構成表編集。
- **元に戻す / やり直し（`Ctrl+Z` / `Ctrl+Y`）**：最大 60 ステップの履歴管理。
- **テーマ・配色カスタマイズ**：内蔵 6 テーマ＋9 項目カラーピッカー＆自動コントラスト計算。

### 使い方

`guitar_mode_studio.html` をダウンロードし、ブラウザで開くだけでオフライン利用できます。

### ライセンス

MIT

## 한국어

### 소개

**Guitar Mode Studio(기타 모드 작곡 및 지판 학습 스튜디오)** 는 **단일 파일, 외부 의존성 제로, 완전 오프라인 지원** 인터랙티브 HTML 작곡 워크벤치입니다(HTML5 + CSS3 + ES6 JS + 인라인 SVG + Web Audio API).

### 주요 기능

- **4개 국어 실시간 전환(중국어 / 영어 / 일본어 / 한국어)**: 현재 작업 상태와 실행 취소 기록을 유지한 채 전체 UI와 Markdown 요약을 즉시 전환합니다.
- **24프렛 인터랙티브 지판**: `0–24` / `0–12` / `12–24` 확대, **스케일 / 다이아토닉 코드(7음 전환) / 자연 하모닉스** 보기, 경과음 오버레이 및 실제 MIDI 음정 재생.
- **가로형 코드 다이어그램(1번줄 위 / 저음줄 아래)**: 개방현 드론 사운드월 코드와 하이 포지션 확장 코드(m9 / m11 / maj9 / maj7#11)를 가로형으로 표시하며 단음 클릭 듣기·스트럼·아르페지오를 지원합니다.
- **4–8현 커스텀 튜닝 편집기 + 카포**: 4/5현 베이스, 6/7/8현 기타, DADGAD, FACGCE 프리셋을 포함하며 줄 추가/삭제, 반음 미세 조정, 드롭 튜닝, 0–12프렛 카포 시뮬레이션을 지원합니다.
- **솔로 모달 인터체인지 레이더 및 vii°7 해결 계산기**: 반주 코드별 차용 가능 스케일과 반음 충돌 경고를 제공합니다.
- **박자·딜레이 계산기 및 톤 가이드**: `4/4`, `3/4`, `6/8`, `5/4`, `7/8` 메트로놈, Tap 템포, 6/8 `2:3` 교차리듬 딜레이 표 및 구간별 톤 메모 표.
- **실행 취소 / 다시 실행(`Ctrl+Z` / `Ctrl+Y`)**: 최대 60단계 히스토리 스냅샷.
- **테마·색상 커스터마이징**: 기본 6종 테마 + 9개 개별 색상 피커 및 자동 대비 텍스트 색상.

### 빠른 시작

`guitar_mode_studio.html` 파일을 내려받아 최신 웹 브라우저에서 바로 열면 오프라인으로 사용할 수 있습니다.

### 라이선스

MIT
