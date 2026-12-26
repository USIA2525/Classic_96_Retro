# Classic 96 Retro (Vivaldi & Chrome)

A mid-1990s retro workstation theme suite for **Vivaldi** and **Google Chrome**, featuring original 16-color VGA pixel-art SVG icons, classic 3D beveled borders, a 16-frame pixel-art spinning globe loading indicator, and a segmented navy progress bar.

---

## What Is Included

### For Vivaldi
1. **`vivaldi-classic96-retro-theme.zip`** — Official Vivaldi Theme package (silver `#C0C0C0`, navy `#000080`, 1920x1080 `#008080` teal wallpaper, and original 24x24 pixel-art SVG toolbar icons).
2. **`classic96-retro-ui.css`** — Companion Custom CSS mod adding 3D beveled frames, sunken Address bar (`Address` / auto-localized `アドレス` in Japanese UI), 16-frame pixel-art spinning globe throbber during page loads, in-flow segmented status bar progress meter, classic diagonal resize grip, and responsive narrow-window layout protection.

### For Google Chrome
3. **`classic96-retro-chrome-ext.zip`** — Companion Manifest V3 Chrome extension designed to pair with the **Classic 96 Retro** Chrome Web Store theme. Adds:
   - A 1996-style 3D window **New Tab** portal (auto-localized English / Japanese `アドレス` search bar, animated 16-frame pixel-art globe, segmented `#000080` communication bar, live clock, and customizable quick links stored locally in `localStorage`).
   - Classic 3D beveled scrollbars on web pages.
   - 100% local execution with zero data collection or external tracking.

---

## Installation (English)

### Vivaldi
1. **Theme**: Open **Settings > Themes > Library**, click **Open Theme**, and select `vivaldi-classic96-retro-theme.zip` (or install from Vivaldi Themes).
2. **Custom CSS**:
   - Open `vivaldi://experiments` and enable **Allow CSS modifications**, then restart Vivaldi.
   - Place `classic96-retro-ui.css` inside an empty folder (e.g., `C:\VivaldiCSS`).
   - Open **Settings > Appearance > Custom UI Modifications** and select that folder.
   - Enable **Settings > Appearance > Status Bar > Show Status Bar** for the segmented progress meter.
   - Restart Vivaldi.

### Google Chrome (Companion Extension)
1. Install the **Classic 96 Retro** theme from the Chrome Web Store.
2. Download and unzip `classic96-retro-chrome-ext.zip` to a permanent local folder.
3. Open `chrome://extensions` and enable **Developer mode** (top right).
4. Click **Load unpacked** and select the extracted folder.
5. Open a new tab to use the Classic 96 Retro portal.

---

## 導入手順 (日本語)

### Vivaldi の場合
1. **テーマの適用**: **設定 > テーマ > ライブラリ** の「テーマを開く」から `vivaldi-classic96-retro-theme.zip` を選択します（または Vivaldi Themes から導入します）。
2. **カスタム CSS の適用（3D 枠線・回転地球儀・下の通信バー）**:
   - アドレスバーで `vivaldi://experiments` を開き、**Allow CSS modifications** を有効にして Vivaldi を再起動します。
   - 空のフォルダを作成して `classic96-retro-ui.css` を配置します。
   - **設定 > 外観 > カスタム UI の変更** でそのフォルダを選択します。
   - 下部の通信バーを表示するため、**設定 > 外観 > ステータスバー** を「ステータスバーを表示」にします。
   - Vivaldi を再起動します。

### Google Chrome の場合（コンパニオン拡張機能）
1. Chrome ウェブストアから **Classic 96 Retro** テーマをインストールします。
2. `classic96-retro-chrome-ext.zip` をダウンロードして任意のフォルダに解凍します。
3. Chrome で `chrome://extensions` を開き、右上の **デベロッパー モード** をオンにします。
4. **パッケージ化されていない拡張機能を読み込む** を押し、解凍したフォルダを選択します。
5. 新しいタブを開くと 1996 年風のスタートページとクラシック 3D スクロールバーが有効になります。

---

## Privacy & License

- **Privacy**: All settings and quick links in `classic96-retro-chrome-ext.zip` are stored locally in your browser (`localStorage`). No data is ever collected or sent to external servers.
- **License**: MIT License. All SVG icons, pixel-art sprites, CSS rules, and extension code in this repository are original works.
