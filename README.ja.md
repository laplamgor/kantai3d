他の言語：[English](https://github.com/laplamgor/kantai3d/blob/main/README.md) [繁體中文](https://github.com/laplamgor/kantai3d/blob/main/README.zh-Hant.md)

> 関連リポジトリ：
> * インストール方法 A (PC Chrome)：[Chrome 拡張機能](https://github.com/laplamgor/kantai3d-chrome-extension)
> * インストール方法 B (PC [poi](https://github.com/poooi/poi))：[Poi プラグイン](https://github.com/laplamgor/kantai3d-poi-plugin)
> * ~~インストール方法 C (PC Proxy)：[KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher)~~（廃止）
> * インストール方法 D (Android)：[GotoBrowser (2.6 以上)](https://github.com/antest1/GotoBrowser) - Kantai3D は設定ページで利用可能
> * ランタイムメタデータ＆アーカイブ：[Kantai3D Depth Maps / metadata2.md](https://github.com/laplamgor/kantai3d-depth-maps)（v5.0 統合パッチをホスト；~~手描き深度マップの投稿受付は非推奨／終了~~）
> * [深度マップ生成器 (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)
> * ~~貢献者向け：[Web ベース深度マップエディタ](https://github.com/laplamgor/kantai3d-online-editor)~~（コントリビュート用途は非推奨；プレビューやゲーム以外の CG でのテスト用途として利用可能）

# Kantai3D
Kantai3D は、艦隊これくしょん（Kancolle - Kantai Collection）のサードパーティ製 MOD です。秘書艦にリアルな透視投影 3D 効果とインタラクティブな揺れ物理効果を追加します。

### 1. 透視投影 3D 効果 (v5.0 で大幅強化)：
![ezgif-5-acf95d0da0e8](https://user-images.githubusercontent.com/11514317/144702625-fcf94f94-adc7-4741-b098-976cf757c556.gif)  
![ezgif-5-651e1f9db9ac](https://user-images.githubusercontent.com/11514317/144702627-36642582-4b92-4af7-8c58-613d7acca56e.gif)

これは Live2D ではありません。**16-bit 精度の深度マップ**を用いたカスタム視差遮蔽マッピング（Parallax Occlusion Mapping, POM）シェーダーにより、3D 光線の遮蔽をシミュレートしています。

**v5.0 の主な新機能：**
- **透視投影 3D（Perspective 3D）**：従来の平面的なチルトに代わり、立ち絵の中心を軸に 3D 空間で回転表示します。チルト 0 時は元画像と完全に一致します。
- **半透明クリフブレンディング**：前景と背景の急激な深度段差を背後の隠れた表面と滑らかに半透明合成し、不自然な引き伸ばしを低減します。
- **モバイルでも快適な高速レンダリング**：4x4 空き領域スキップと、カーソルワープやジャイロ中断を防ぐスムージング制御により、モバイル環境でも 60 FPS 以上で動作します。

### 2. インタラクティブ揺れ物理 (v5.0 で強化)：
![ezgif-7-39734d119569](https://user-images.githubusercontent.com/11514317/134775124-3ceb0bc6-a425-47c9-8219-5fb181767ade.gif)  
![ezgif-5-7d7de6bb4a51](https://user-images.githubusercontent.com/11514317/144702132-9954f9ad-f43a-41f3-8db9-6eceda3ca156.gif)

v5.0 ではカメラの傾きや呼吸モーションに加えて、**カーソルがかすめた際の物理衝突**や**クリック＆ドラッグによる弾性引っ張り**に対応し、静止時の自動スリープも備えています。

### 3. ゲーム内 UI トグル (v5.0 で更新)：
![download](https://user-images.githubusercontent.com/11514317/166011636-9b9a93cc-5786-4983-91a1-963da70ce514.png)

ゲーム内の設定パネルから以下を切り替えられます：
- **120 FPS**（PC 版クライアント）
- **Kantai3D V5.0**（全体のオン／オフ）
- **この立ち絵 3D**（v5.0 新機能）：最後に読み込まれた立ち絵の ID を表示し、その立ち絵のみ 3D 効果を個別に無効化・再有効化できます（即時反映、設定はローカル保存）。

# 対応 CG

1. **[AI 生成 16-bit 深度マップ (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)**
   - 現在メインとなる推奨方式で、ほぼすべての艦船 CG に対応しています。
   - **Apple Depth Pro 2** モデルによって自動生成された 16-bit 深度データと揺れ領域マスクを使用し、従来の手描き深度マップを大幅に上回る品質を実現しています。
2. ~~[カスタム手描き深度マップ](https://github.com/users/laplamgor/projects/3/views/1)~~（**非推奨**）
   - Apple Depth Pro 2 による AI 生成深度マップが品質面で手描きを上回ったため、手描きマップのメンテナンスおよび募集は終了しました。

# インストール方法

現在、Kantai3D は以下のプラットフォームで利用可能です：

PC Chrome ユーザーは [Chrome 拡張機能](https://github.com/laplamgor/kantai3d-chrome-extension) をご確認ください。

PC [poi](https://github.com/poooi/poi) ユーザーは、ブラウザのプラグインマネージャーで [プラグイン](https://github.com/laplamgor/kantai3d-poi-plugin) をインストールしてください。

~~他の PC ユーザーは [KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher) を使用してインストールできます。~~  
~~KCCP パッチャーは [KC Cache Proxy](https://github.com/Tibowl/KCCacheProxy) が必要です。~~（廃止）

Android ユーザーは [GotoBrowser](https://github.com/antest1/GotoBrowser) を使用できます。Kantai3D を標準機能として内蔵したサードパーティ製艦これブラウザアプリです。

# ~~カスタム深度マップの貢献~~（非推奨）

> **非推奨：** 手描き深度マップのコントリビュート受付は終了しました。**Apple Depth Pro 2**（[kantai3d-depth-gen](https://github.com/laplamgor/kantai3d-depth-gen)）によって自動生成される 16-bit 深度マップが、精度・ディテールともに手描きを大きく上回っているためです。

[Web ベース深度マップエディタ](https://github.com/laplamgor/kantai3d-online-editor) および [深度マップリポジトリ](https://github.com/laplamgor/kantai3d-depth-maps) は、v5.0 透視投影 3D シェーダーのプレビューや、ゲーム以外の CG でのお試し用途として引き続き利用できます。

# 免責事項
Kantai3D は公式に承認されたプログラムではありません。DMM の利用規約に違反する可能性があります。

Kantai3D はローカルのゲームクライアント（main.js）を変更して視覚効果を実現しますが、ゲーム内 API のリクエストやレスポンスを変更せず、通常のゲームプレイやバランスに影響を与えません。

ご自身の責任でご利用ください。

この MOD 単体では、元のゲームデータは一切含まれていません。アーカイブされた旧カスタム深度マップは手描きですが、AI 生成の深度マップは著作権上の配慮からオープンソースリポジトリには含まれていません。

ご質問やご不明点がある場合は、laplamgor@gmail.com までご連絡ください。（日本語が苦手なため、英語で返信する場合があります）
