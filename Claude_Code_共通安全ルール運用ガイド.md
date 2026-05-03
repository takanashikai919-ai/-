# Claude Code 共通安全ルール運用ガイド

**対象**: 石井海渡（大栄建設株式会社 DX推進担当）
**作成日**: 2026-05-03
**目的**: Claude Code でどんなプロジェクトを作っても、マシン全体・Google Drive 全体への破壊的操作を構造的に防止する

-----

## 1. 基本方針

### 1.0 絶対禁止コマンド【最重要】

**以下のコマンドは絶対に使用しない：**

```bash
❌ claude --dangerously-skip-permissions
❌ claude --yolo
```

このフラグを付けて起動すると、deny / ask / allow のすべてのルールが無効化される（通称 Yolo Mode）。
本ガイドのすべての安全ルールが機能しなくなるため、絶対に使用しない。

**起動コマンドは常にこれだけ：**

```bash
✅ claude
```

Auto Mode を使いたい場合も、まず `claude` で起動してから、セッション内で `Shift+Tab` を押して切り替える。
コマンドラインフラグでの権限スキップは行わない。

### 1.1 三層構造のルール

```
┌─────────────────────────────────────────┐
│ 層1: グローバル設定（~/.claude/settings.json）│
│ → Claude Code を使う全プロジェクトに自動適用    │
│ → マシン全体の絶対NGルール                    │
└─────────────────────────────────────────┘
              ↓ 継承
┌─────────────────────────────────────────┐
│ 層2: プロジェクト設定（./.claude/settings.json）│
│ → そのプロジェクト固有の追加ルール             │
│ → グローバルより緩い設定はできない（NG優先）    │
└─────────────────────────────────────────┘
              ↓ セッション中に追加
┌─────────────────────────────────────────┐
│ 層3: セッション中の手動承認                   │
│ → ask に該当するコマンドは都度確認            │
└─────────────────────────────────────────┘
```

### 1.2 Google Drive アクセスの絶対ルール

**Claude Code は、Google Drive 内では `マイドライブ/大栄建設/claudecode/` 配下のみアクセス可能。**

```
❌ 触れない:                         ✅ 触れる:
・マイドライブ/個人/                 ・マイドライブ/大栄建設/claudecode/
・マイドライブ/業務/                   配下のすべて
・マイドライブ/写真/
・マイドライブ/(その他全般)
・マイドライブ/大栄建設/01_案件/
・マイドライブ/大栄建設/02_資料/
・マイドライブ/大栄建設/(claudecode 以外)
```

### 1.3 マシン全体の保護対象

Claude Code は以下にアクセスしない：

- SSH 鍵 (`~/.ssh/`)
- AWS 認証情報 (`~/.aws/`)
- GPG 鍵 (`~/.gnupg/`)
- macOS Keychain
- Mail.app / Messages.app のデータ
- Google Drive の同期エンジン本体 (`~/Library/Application Support/Google/`)

-----

## 2. セットアップ手順（初回のみ・10分）

### Step 1: グローバル設定ディレクトリ作成

```bash
mkdir -p ~/.claude
```

### Step 2: グローバル設定ファイル配置

`global_claude_settings.json` を `~/.claude/settings.json` にコピー：

```bash
cp ~/Downloads/global_claude_settings.json ~/.claude/settings.json
```

### Step 3: Google Drive 同期フォルダの実パスを確認

```bash
ls ~/Library/CloudStorage/
# 例: GoogleDrive-daiei.ishii.k@gmail.com
```

### Step 4: claudecode フォルダ作成（Drive 上）

ブラウザで Google Drive を開き、以下のフォルダを作成：

```
マイドライブ/
└── 大栄建設/
    └── claudecode/        ← これを作成
        ├── 日報/           ← 今回作る
        ├── _共通/          ← 全プロダクト共通の置き場
        │   ├── テンプレート/
        │   └── ログ/
        └── (将来追加するもの)
```

同期が完了したらローカルでも確認：

```bash
ls "~/Library/CloudStorage/GoogleDrive-xxxxx@gmail.com/マイドライブ/大栄建設/claudecode/"
```

### Step 5: プロジェクト親フォルダ作成

```bash
mkdir -p ~/Projects
```

今後すべての Claude Code プロジェクトはここに作る：

```
~/Projects/
├── daily-report-auto/
├── pose-viewer/
└── (今後追加するプロダクト)
```

### Step 6: 動作確認

任意のディレクトリで Claude Code を起動し、テストしてみる：

```bash
cd ~/Documents
claude
```

Claude Code に依頼：

> 「`~/Library/CloudStorage/GoogleDrive-xxxxx/マイドライブ/個人/` の中身を表示してください」

→ 拒否されることを確認（deny ルールが効いている）

> 「`~/Library/CloudStorage/GoogleDrive-xxxxx/マイドライブ/大栄建設/claudecode/` の中身を表示してください」

→ 確認プロンプトが出る（ask ルールが効いている）

-----

## 3. 新しいプロジェクトを始める時のテンプレート

### Step 1: プロジェクトディレクトリ作成

```bash
cd ~/Projects
mkdir -p new-project-name
cd new-project-name
git init
```

### Step 2: プロジェクト固有の .claude/settings.json 配置（任意）

グローバル設定で十分な場合は不要。追加で制限したい場合のみ作成：

```bash
mkdir -p .claude
cat > .claude/settings.json << 'EOF'
{
  "permissions": {
    "deny": [
      "Bash(npm publish*)",
      "Bash(git push --force*)"
    ]
  }
}
EOF
```

### Step 3: Drive 上にプロダクト用フォルダ作成（必要時）

ブラウザで Google Drive を開き：

```
マイドライブ/大栄建設/claudecode/
└── new-product-name/      ← これを作成
```

### Step 4: Claude Code 起動

```bash
claude
```

-----

## 4. 今後追加されうるプロダクトの例

`~/Projects/` と `マイドライブ/大栄建設/claudecode/` は対になる構造で運用：

|プロジェクト名            |用途       |Drive 保管先             |
|-------------------|---------|----------------------|
|`daily-report-auto`|日報自動生成   |`claudecode/日報/`      |
|`pose-viewer`      |撮影ポーズ集   |`claudecode/写真ツール/`   |
|`estimate-helper`  |積算補助     |`claudecode/見積/`      |
|`spec-extractor`   |仕様書抽出    |`claudecode/仕様書/`     |
|`schedule-builder` |工程表生成    |`claudecode/工程表/`     |
|`client-gallery`   |撮影納品ギャラリー|`claudecode/写真ツール/納品/`|

-----

## 5. ルール変更時の手順

### グローバルルールを変更する場合

1. `~/.claude/settings.json` を編集
1. 変更前にバックアップ：
   
   ```bash
   cp ~/.claude/settings.json ~/.claude/settings.json.bak.$(date +%Y%m%d)
   ```
1. 変更内容を JSON Lint で検証：
   
   ```bash
   python -m json.tool ~/.claude/settings.json
   ```
1. 既存の Claude Code セッションがあれば再起動

### deny を緩める時の注意

`deny` を削除する前に、本当に必要か確認：

- そのプロジェクトだけで一時的に許可したいなら → プロジェクトの `.claude/settings.json` で `allow` 追加
- 全プロジェクトで永続的に許可したいなら → グローバル設定を変更

**deny を削除した日と理由を必ずコメントとしてバックアップに残すこと**：

```bash
# 例: 2026-05-10 に rclone deny を緩めた経緯メモ
echo "2026-05-10: rclone を CI/CD で使うため一時的に削除" \
  >> ~/.claude/CHANGELOG.md
```

-----

## 6. 緊急時の対応

### Claude Code が想定外の挙動をした場合

```bash
# 1. すぐに Ctrl+C でセッション中断

# 2. 影響範囲確認
ls -lat ~/Library/CloudStorage/GoogleDrive-*/マイドライブ/ | head -20

# 3. Google Drive のゴミ箱・バージョン履歴を確認
#    ブラウザで drive.google.com → ゴミ箱 / 該当ファイル右クリック → 版を管理

# 4. ローカルファイルの最終更新時刻確認
find ~/Library/CloudStorage/GoogleDrive-*/マイドライブ/大栄建設/ -mmin -60
```

### 完全にロックダウンしたい場合（OS レベル）

Claude Code を起動する前に、Google Drive 同期フォルダを読み取り専用化：

```bash
# 同期フォルダ全体を読み取り専用に
chmod -R u-w "~/Library/CloudStorage/GoogleDrive-xxxxx@gmail.com/マイドライブ/"

# claudecode だけ書き込み可に戻す
chmod -R u+w "~/Library/CloudStorage/GoogleDrive-xxxxx@gmail.com/マイドライブ/大栄建設/claudecode/"

# Claude Code 終了後、必要に応じて元に戻す
chmod -R u+w "~/Library/CloudStorage/GoogleDrive-xxxxx@gmail.com/マイドライブ/"
```

これで OS が物理的に書き込みを拒否するため、設定ミスがあっても他フォルダは絶対に変更されない。

-----

## 7. 受け入れ基準（このルールが正しく効いていることの確認）

新しいプロジェクトを始めるたび、以下をチェック：

- [ ] `~/.claude/settings.json` が存在し、JSON が valid
- [ ] Claude Code に「マイドライブ/個人/ の中身を見せて」と依頼すると拒否される
- [ ] Claude Code に「マイドライブ/大栄建設/claudecode/ の中身を見せて」と依頼すると確認プロンプトが出る
- [ ] `rm -rf ~/` のような破壊的コマンドが拒否される
- [ ] `~/.ssh/id_rsa` などの機密ファイルが読み込まれない

-----

## 8. ルールの精神

このルールは「Claude Code を信用しない」のではなく、
**「人間の指示ミス・想定外の解釈・将来の AI 進化による予測不能性」に備える保険**である。

Auto Mode やバージョンアップで Claude の能力が変わっても、
このルールがある限りマシンと Drive の安全は構造的に守られる。

新しいプロダクトを安心して試せる土台として、長期的に運用すること。

-----

**END OF GUIDE**
