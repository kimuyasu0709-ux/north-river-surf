# North River Surf リブランド計画

## Context（背景）

`/Users/apple/north-river-surf` は、もともとサーフショップのデモとして作られたものを土台に、すでに「**California Board Company**」名義で**9ページ完成済み**の本格的な静的サイトに作り込まれている（ネイビー `#0D1B2A` ＋イエロー `#F5C518` ＋ Oswald 書体、独自アセット一式、1774行CSS）。

これを実在店「**North River Surf**」のデモサイトへ**フル・リブランド**する。現状には2つの問題がある：

1. **重複フォルダ** — `north-river-surf` と `/Users/apple/surfshop` がバイト単位で同一の重複コピー。プレビュー（`.claude/launch.json`）は `surfshop` を配信中。→ **north-river-surf に一本化**する（決定済み）。
2. **残存プレースホルダ** — 全9ページに前身サイト（nameless）由来の仮データが残る：電話 `000-0000-0000`、メール欄に `www.nameless1ban.com`（URLが誤って入っている）、住所 `〒920-0277 石川県河北郡内灘町千鳥台3-201-3`、波情報リンク・地図も石川県（内灘）特化。

ゴール：店名・連絡先・地域情報・配色・ロゴ・書体・写真まで、North River Surf の実ブランドに完全に置き換えた、スマホ対応の動くデモサイト。

> **進め方（厳守）**：
> 1. このプランは `north-river-surf/plan.md` として保存し、正本とする。
> 2. **各フェーズの作業を実行する前に、毎回 `north-river-surf/plan.md` を読み直してから**着手する。
> 3. フェーズは**1つずつ**実行する。着手前にユーザーへ具体的な変更内容を提示し、承認を得てから作業する。完了ごとに結果を報告し、次フェーズの承認を求める。

---

## 確定した North River Surf 実データ（公開情報より）

| 区分 | 値 |
|---|---|
| 店名 | North River Surf／ノースリバーサーフ |
| 住所 | 〒920-0268 石川県河北郡**内灘町**ハマナス1-134 |
| 地図座標 | 36.652783, 136.640398 |
| Instagram | https://www.instagram.com/north_river_surf |
| サイト | nrs1173.com（※現在こちらから接続不可・要確認） |
| サービス | サーフレッスン／ボード・ウェットレンタル／SUP体験／ショップ（ダイビングも扱う） |
| 定休日 | 無休 |

> **重要**：North River Surf は前身サイト（nameless）と**同じ内灘町**にある。よって weather.html の波・風・天気リンク、および地図の地域はそのまま流用可能。地図のマーカー・住所だけ上記座標／ハマナス1-134 に更新すればよい。

### 要確認（情報が割れている／未取得）

| 項目 | 状況 |
|---|---|
| **電話番号** | ✅確定 `090-2379-5241`（Instagram公式プロフィールより） |
| **営業時間** | 未確定（`10:00-21:00` か `10:00-19:00`）。Instagram bio に記載なし — 要確認 |
| **取扱ブランド** | justice surfboard／billabong（ビラボン）ウェット／episode ウェット／sharp eye（シャープアイ）／ミディアム／レイジーボーイ（shop.html の文言に活用可） |
| **メールアドレス** | 未取得（現状はメール欄に URL が誤って入っている）— 実アドレス要提供 |
| **ロゴ** | North River Surf のロゴ画像（SVG/PNG）。なければ現行 `images/logo.svg` をベースに作成 |
| **配色** | ブランドカラー（現状ネイビー＋イエロー）。指定なければ現状維持 or Instagram のトーンに寄せる |
| **書体** | 現状 Oswald＋Noto Sans JP。指定なければ維持 |
| **写真** | ヒーロー／各サービス／ABOUT／ギャラリー用の実写真（Instagram から流用可否含め確認） |

> 揃ったものから着手し、未確定分は現行アセットを仮置きにして進行する。

---

## Phase 1 — フォルダ一本化 ✅完了

> surfshop 削除済み。launch.json は**ルート `/Users/apple/.claude/launch.json`** の `surfshop` を `north-river-surf`（port 4523）へ変更（※プレビューが参照するのはこのルート版。プロジェクト内 `.claude/launch.json` も更新済み）。



1. `/Users/apple/surfshop` を削除（north-river-surf と完全同一のため安全）。
2. `north-river-surf/.claude/launch.json` を編集：
   - `name`: `surfshop` → `north-river-surf`
   - `runtimeArgs` の `--directory /Users/apple/surfshop` → `/Users/apple/north-river-surf`（ポート 4523 は維持）

---

## Phase 2 — テキスト・連絡先の一括置換（全9ページ）✅完了

> 完了内容：店名→North River Surf、電話→090-2379-5241、住所→ハマナス1-134、メール欄→公式サイト nrs1173.com（ラベルMAIL→WEB・リンク化）、地図座標更新、Instagramリンク設定、営業時間10:00-21:00／無休。contactページでプレビュー検証済み（残存ゼロ）。
> **未確定で仮置き**：営業時間（10:00-21:00／要確認）、メールアドレス（未取得のためWEB表示で代替）。SUP/ロッカーのサービス文言は現状維持（要確認）。フッターのメールアイコン横が現状サイトURL表示（実メール提供時に整える）。

対象ファイル：`index.html` / `services.html` / `about.html` / `shop.html` / `rental.html` / `school.html` / `locker.html` / `weather.html` / `contact.html`

- **店名**：`California Board Company`（`<title>`・ロゴ`alt`・フッター copyright `© California Board Company. All Rights Reserved.`・about等の見出し）→ North River Surf 表記へ。
- **連絡先**（footer・contact.html・about.html の店舗情報ブロック）：
  - `000-0000-0000` → 実TEL（`tel:` リンクも合わせる。番号は要確認）
  - `www.nameless1ban.com` → 正しいメール（`mailto:` 化。アドレス要提供）
  - `〒920-0277 石川県河北郡内灘町千鳥台3-201-3` → `〒920-0268 石川県河北郡内灘町ハマナス1-134`
  - `contact.html` の営業時間（10:00-21:00／要確認）・定休日（無休）を記入。
- **地図**（`about.html` の OpenStreetMap `iframe` の `bbox`/`marker` ＋ Google マップリンクの `query`）→ ハマナス1-134／座標 `36.652783, 136.640398` に更新。
- **波・風・天気リンク**（`weather.html` の7枚の `link-card`）→ **内灘町で同一のため流用可。変更不要**（リンク切れだけ Phase 5 で確認）。
- **SNS リンク**（フッター等の `href="#"`）→ Instagram `https://www.instagram.com/north_river_surf` へ。
- **サービス整合**（index/services のカード）：現行4種（SCHOOL / SHOP / RENTAL / SURFBOARD LOCKER）を実サービス（レッスン・レンタル・SUP・ショップ）に合わせて文言調整。SUP の扱いを追加するか確認。

> 置換は grep で全出現箇所を洗い出してから実施。完了後 `grep -rn "California Board Company\|nameless\|000-0000\|内灘\|千鳥台" *.html` で残存ゼロを確認。

---

## Phase 3 — ビジュアル・リブランド ✅完了

> 完了内容：アクセント `--color-accent` を **#E0A23C（ゴールデン・サンド）** に変更（ネイビー `--color-dark #0D1B2A` は維持＝ロゴ最濃色 #000B25 と整合）。ロゴは `Desktop/shop_logo.png`（白地ネイビー）から **透過版 `images/logo.png`（ネイビー）と `images/logo-white.png`（白抜き）** を生成（輝度→アルファ、480×160）。既存の `.logo-img--white/--black` 切替機構を使い、ヘッダーは白ロゴ（ヒーロー上）↔ネイビーロゴ（白ヘッダー）、フッター（紺地）は白ロゴ。全9ページの `<link>` に `?v=1` を付与（キャッシュ対策）。プレビューで computed value 検証済み。
> 注：プレビューのスクショでロゴ周囲に出る市松模様は透過PNGの表示上の癖（実ブラウザでは正常）。

- **配色／書体**：`css/style.css` 冒頭の `:root` 変数を更新
  - `--color-accent: #F5C518` / `--color-dark: #0D1B2A` → North River Surf のブランドカラー
  - フォント変更時は `--font-en` / `--font-ja` と全HTMLの Google Fonts `<link>` を差し替え
- **ロゴ**：`images/logo.svg` を差し替え。白抜き版が必要な箇所（フッター等）も用意。アセット内の `02_logos/` も更新。
- カラー変更が CSS 変数で吸収しきれない直書き箇所（グラデーション等）は grep で確認し追従。

---

## Phase 4 — 画像差し替え（一部着手）

`surf_img/` 配下の写真を North River Surf の素材へ：

- ヒーロー：`.../01_images/hero_surfing_wave.png`
- サービスカード4種：`service_school_lesson` / `service_shop_interior` / `service_rental_boards` / `service_space_rental_room`
- **ABOUT：✅完了（実画像スライドショー確定）** — `images/about/` の実写を `.about__slide` に採用（index・about 両方）。当初 about-1〜8.jpg の8枚（Desktop/gallery_edited_images 由来、長辺1300pxにJPEG最適化）を投入後、ユーザー指示で**ボード単品(about-2,6)・桜(about-4)・夕日(about-7)・ウェットスーツ(about-8)を順次削除**。その後ユーザー追加写真 `Desktop/surt_img.png`（"surf-img.png"の打ち間違い・波に乗るサーファー／内灘の防波堤背景）を長辺1300pxJPEGに最適化して `about-7.jpg`（982×1300/272KB）として4枚目に追加。**最終構成＝サーフィン関連4枚：about-1（サーフ練習）/ about-3（ビーチのボード＋人）/ about-5（海でのレッスン）/ about-7（波乗り）**。先頭 about-1 に `is-active`＋alt、残りは `alt="" aria-hidden`。ドットはJS自動生成（4個）。削除した5枚は orphan のため実ファイルも削除済み（images/about に残るのは 1/3/5/7 のみ）。縦長対応で `.about__img img` の object-position は `center 50%`。CSS `?v=9`（HTMLのみの増減時は `?v=` 据え置き）。
- ABOUT 内観写真は未提供（店内写真はユーザー指示で不採用）

### Phase 4b — ギャラリー → BRANDS マーキー ✅完了

> index.html の「GALLERY」セクションを **BRANDS**（取扱ブランドのロゴが横スクロール）に変更。ロゴ5点（`Desktop/web_logo_assets/` 由来：billabong / eye-wave=Sharp Eye / justice-surfboard / lbs / medium）を透過余白トリム＋高さ160pxにリサイズし `images/brands/` に格納（14〜32KB）。`.brand-marquee/.brand-track/.brand-item`（高さ60px・object-fit:contain・gap64・brand-scroll 45s・ホバー停止・両端フェードmask・reduced-motion対応）を css/style.css に新設。5ブランド×6=30アイテムでシームレスループ（トラック幅4333px）。CSSは `?v=5`。PC/スマホで検証済み（画像破損0）。
> 旧スクショ `surf_img/surf/*.png` は未参照（残置）。
> **追記**：当初あった「VIEW MORE → Instagram」ボタンは Phase 4f でフッターへ移設（削除）。セクションの命名も `.instagram*` → `.brands*` に全リネーム済み（Phase 4f）。BRANDS見出し `.brands .section-label` は 24px/700/ネイビー/letter-spacing0.18em に強調、`.brands` の上余白は `padding: 40px 0 80px`（モバイル `28px 0 56px`）に詰めた。

### Phase 4c — ヒーロー刷新（背景動画＋文言）

> **段取り①完了**：見出し `SURF / EVERY / DAY`、サブ「内灘の海で、サーフィンスクール毎日開催中。」に変更。SCROLL DOWN は `#about`。
> **ヒーロー背景画像（更新）**：当初は夕日フォイル(`images/hero.jpg`)→ **ユーザー提供の空撮店舗写真 `images/hero-shop.jpg`（Desktop/shop_outsid.png由来・1672×941・JPEG280KB）に差し替え**。ネイビー屋根の上に白文字が乗りコントラスト良好。店舗サインも映える。`images/hero.jpg`(夕日フォイル)は未参照（残置）。
> **段取り②（未）＝動画待ち**：ユーザー提供の動画を `images/hero.mp4` に置き、ヒーローの `<img class="hero__img">` を `<video class="hero__video" autoplay muted loop playsinline poster="images/hero.jpg">` に差し替え。モバイルも自動再生。`.hero__video{width/height100%;object-fit:cover}` をCSS追加＋`?v=`繰り上げ。※当環境で動画圧縮不可＝渡されたファイルをそのまま使用。
- ギャラリー（index のマーキー）：`surf_img/surf/スクリーンショット *.png` 8枚 → 実写真へ
- 素材未提供の間は現行画像をプレースホルダとして残置。

### Phase 4d — SHOP アイテム画像＋価格 ✅完了（価格はプレースホルダ）

> shop.html の ITEMS（3カテゴリ×4＝12カード）の「準備中」を実画像に差し替え：
> - **サーフボード**：`Desktop/item.png`（赤ロングボード）→ `images/shop/surfboard.jpg`（590×784/120KB）。4枚とも同一画像。`object-fit:cover`。
> - **アクセサリー**：`Desktop/item2.png`（茶フィン）→ `images/shop/accessory.jpg`（長辺800px/44KB）。4枚とも。`cover`。
> - **ウェットスーツ**：`Desktop/wet_suit.png`（黒×ヒョウ柄／※指定名は wet_suits.png だったが実体は単数 wet_suit.png）→ `images/shop/wetsuit.jpg`（545×1000/148KB）。4枚とも。縦長のため当初 `contain`（白余白）だったが左右余白が気になるとの指摘で **`.item-card__img--tall`（aspect-ratio 3/4 ＋ object-fit:cover ＋ object-position:center 35%）** に変更し余白解消。
> - CSS追加：`.item-card__img img{width/height100%;object-fit:cover}`、`.item-card__img--tall`。
> - **価格**：全12カードのアイテム名下に `<p class="item-card__price">¥0000</p>` を追加（CSS `.item-card__price`＝Oswald/15px/600/ネイビー）。**¥0000 はプレースホルダ＝実価格未確定**。

### Phase 4e — 各サービスの料金・文言 ✅完了（一部プレースホルダ）

> - **SCHOOL**（school.html）：レッスン料 `¥0000` → **¥5,000 / 1名**。
> - **RENTAL**（rental.html）：SURFBOARD **¥3,000** / WETSUIT **¥2,000** / SET **¥5,000**、単位は当初 `1日`→ **`2時間`** に変更。
> - **SHOWER → ORDER に転換（Phase 4g 参照）**：当初コインシャワー（shower.html）だったが、**サービス3番を「オーダー（ウェットスーツのフルオーダー）」に変更**。FEATURE「徒歩5分」等のコインシャワー文言は ORDER 化で全廃。

### Phase 4f — フッターに Instagram 移設＋命名統一・不具合修正 ✅完了

> - **Instagramリンク移設**：index の BRANDS 末尾「VIEW MORE → Instagram」ボタンを削除し、**全9ページのフッターロゴ下に Instagramアイコン＋リンク**を設置（`.footer__social`、アイコン=`08_social_instagram_icon.png` を `filter:brightness(0) invert(1)` で白化、28×28、href=`https://www.instagram.com/north_river_surf`）。モバイルはロゴと縦並び中央寄せ。
> - **命名統一**：`.instagram*`（HTMLのclass＋コメント、css の全セレクタ）→ `.brands*` に全リネーム。フォローボタンの実Instagram URL は意図的に保持。
> - **ハンバーガーメニュー不具合修正**：サブページ（`header scrolled`）やスクロール時にメニューを開くとリンク文字が紺×紺で不可視だった。`.header.nav-open.scrolled .nav-list__item{color:白}`（詠度を上げて `.header.scrolled .nav-list__item` の紺を上書き）を追加して解消。

### Phase 4g — 2日目セッションの調整 ✅完了

> - **WEATHER をメニューから削除**：全9ページのヘッダーナビ＋フッターメニューから WEATHER の `<li>` を削除（計18箇所）。メニューは HOME/SERVICES/ABOUT/CONTACT の4項目。`weather.html` ファイルは残置（メニュー未リンク）。
> - **CONTACT ページ**：リードを「スクール・レンタルのご予約や商品についての質問など、お気軽にお問い合わせください。」に変更。お問い合わせ種別の「コインシャワー」→「商品」(value=product)。SHOP INFORMATION 内に Instagram 行（アイコン＋@north_river_surf リンク）追加。
> - **各料金**（既出 Phase 4e）：SCHOOL ¥5,000・RENTAL ¥3,000/¥2,000/¥5,000（2時間）。
> - **SHOP 画像の表示**：ウェットスーツのみ縦長対応 `.item-card__img--tall`（3/4・cover・object-position center 35%）で左右余白を解消。各アイテムに `¥0000` プレースホルダ価格。
> - **BRANDS マーキー拡張**：取扱ブランドに **FU・WAX / PRO-LITE** を追加（`Desktop/fu-wax_logo.png` `pro_lite_logo.png` を余白トリム＋高さ160pxで `images/brands/fu-wax.png` `pro-lite.png` 化）。**7ブランド×6セット＝42アイテム**に再構築（`translateX(-50%)` の2ハーフ同一を維持）。
> - **BRANDS 背景色**：`var(--color-white)` → **`var(--color-gray-bg)`（#F8F8F8）＝About と同色**。
> - **フッター背景色**：屋根の青(#3B4C64)を一旦試したが、最終的に**当初のネイビー `var(--color-dark)` #0D1B2A に戻した**（`--color-footer` 変数は削除済み）。
> - **フッター（モバイル）余白調整**：重複/未使用の `.footer__social`・`.footer__social-link` ルールを削除。`.footer__logo` gap 16→10px、`.footer__inner` gap 32→24px で Instagram周りの間延びを解消。
> - **サービス3番 SHOWER → ORDER**：コインシャワーを廃し「オーダー（ウェットスーツのフルオーダー）」へ。`shower.html`→**`order.html`** にリネーム、index/services のカード（ORDER/オーダー/説明文/画像=images/shop/wetsuit.jpg/リンク）と詳細ページ（見出し・リード「あなただけの、一着を。」・本文・FEATURE3項目・PRICE=**要お見積り**）を全面更新。旧 shower/コインシャワー参照ゼロを確認。

> **CSS バージョンは現在 `?v=25`**（v=9→25 まで更新。**CSS変更のたび全9HTMLでインクリメント必須**。HTMLのみの変更時は据え置き）。

### Phase 4 残タスク（次回・要ユーザー情報）

- SHOP 全12アイテムの**実価格**（現在すべて `¥0000`）
- ヒーロー**背景動画**（Phase 4c 段取り②・動画ファイル待ち）
- 営業時間（10–21時 or 10–19時）・実メールアドレス（Phase 2 からの保留）
- ORDER 詳細ページのアイコンは旧コインシャワー用バッジを流用中（専用アイコンに差し替え可）
- 不要なら `weather.html` ファイル自体の削除可（現在メニュー未リンクで残置）

---

## Phase 5 — 検証 ✅完了（写真は現状プレースホルダのまま）

> 結果：旧ブランド文字列ゼロ／全9ページ実在・内部リンク健全／参照画像404なし／コンソールエラー・ネットワーク失敗なし（index・about）。スマホ375px でハンバーガー開閉OK（紺ドロワー・白リンク・HOMEにゴールド下線）。PC幅でロゴ出し分け・地図iframe（新bbox）・連絡先・フォーム表示OK。
> **修正**：トップの service カードのリンク先 `services.html#school/#shop/#rental/#space`（アンカー不在で先頭飛び）→ 各個別ページ `school/shop/rental/locker.html` に変更。
> 注：プレビューのスクショで本文が白く写るのは JS のスクロール時フェードイン演出（`.reveal`）のため。実表示は正常。

1. `preview_start`（name `north-river-surf`、port 4523、`/Users/apple/north-river-surf` 配信）で起動。
2. 全9ページを巡回：ヘッダー／ハンバーガー（スマホ）／フッター／リンク切れ確認。
3. `preview_resize` で 375px（スマホ）と PC幅の両方を確認。
4. contact フォームの表示、weather リンクの遷移、about の地図表示を確認。
5. `grep` で旧ブランド文字列（California Board Company / nameless / 000-0000 / 内灘 等）の残存ゼロを最終確認。
6. `preview_screenshot` でトップ＋主要ページの仕上がりを共有。

---

## 主要ファイル

- HTML（9枚）：`north-river-surf/{index,services,about,shop,rental,school,order,weather,contact}.html`（旧 locker.html→shower.html→**order.html** に変遷。weather.html はメニュー未リンクだが残置）
- `north-river-surf/css/style.css`（`:root` は冒頭）
- `north-river-surf/images/logo.svg`、`north-river-surf/surf_img/**`
- `north-river-surf/.claude/launch.json`
- `north-river-surf/js/main.js`（店舗データなし・変更ほぼ不要）
- 削除：`/Users/apple/surfshop`
