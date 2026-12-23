---
title: AWS CDK コマンドアップデート 2026
mdc: true
addons:
  - '@slides/ui'
fonts:
  sans: 'Noto Sans JP'
  serif: 'Noto Sans JP'
  mono: 'Fira Code'
routerMode: hash
layout: title
---

<!-- slide-id: s-11436693fbeee976 -->
**JAWS-UG CDK支部 #27 2026年のAWS CDK振り返り会**

# AWS CDKコマンドアップデート2026

2026.12.23（水）\
池田 晃尚（[@akikii\_\_](https://x.com/akikii__)）

<div class="absolute right-8 bottom-8">
  <img src="/images/aboutme/eye-catch.png" class="h-36" />
</div>

---
layout: profile
image: /images/aboutme/me.jpeg
name: アキキー | 池田 晃尚
transition: slide-left
---

<!-- slide-id: s-9f3c1a7b2e4d6f80 -->
<ProfileItem icon="/images/aboutme/mates-logo.png" name="株式会社メイツ">

- バックエンドエンジニア / SRE

</ProfileItem>

<ProfileItem title="推しサービス" icon="/images/aboutme/awscdk.dio.png" name="AWS CDK">

- JAWS-UG CDK支部
- AWS Community Builders<br><span style="font-size:0.7em">Dev Tools, 2026〜</span>

</ProfileItem>

---
layout: default
---

<!-- slide-id: s-catalog-commands-2026 -->

# 新しいコマンド

<div class="catalog-list">

- $ cdk publish-assets <span class="unstable-tag">unstable</span> <span class="catalog-date">2026-04-01</span>
- $ cdk diagnose <span class="unstable-tag">unstable</span> <span class="catalog-date">2026-04-29</span>
- $ cdk orphan <span class="unstable-tag">unstable</span> <span class="catalog-date">2026-04-29</span>
- $ cdk validate <span class="unstable-tag">unstable</span> <span class="catalog-date">2026-06-15</span>
- $ cdk lsp <span class="catalog-date">2026-07-16</span>
- $ cdk explore <span class="catalog-date">2026-10-30</span>

</div>

---

<!-- slide-id: s-catalog-options-2026 -->

# 追加されたオプション

<div style="display:flex; gap:3rem; margin-top:1rem;" class="catalog-list">
<div style="flex:1;">
<div class="catalog-group-block"><div class="catalog-group-name">init</div>
<ul>
<li>cdk init --project</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">synth</div>
<ul>
<li>cdk synth --watch</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">diff</div>
<ul>
<li>cdk diff --fail-on</li>
<li>cdk diff --allow-change</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">deploy</div>
<ul>
<li>cdk deploy --revert-drift</li>
<li>cdk deploy --require-approval</li>
<li>cdk deploy --allow-change</li>
</ul></div>
</div>
<div style="flex:1;">
<div class="catalog-group-block"><div class="catalog-group-name">destroy</div>
<ul>
<li>cdk destroy --concurrency</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">import</div>
<ul>
<li>cdk import --notification-arns</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">bootstrap</div>
<ul>
<li>cdk bootstrap --permissions-boundary-all-roles</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">全体オプション</div>
<ul>
<li>--debug-app / --debug-cli</li>
<li>--express</li>
</ul></div>
</div>
</div>
---

<!-- slide-id: s-0455496641ad185b -->
<div class="release-banner">v2.1116.0 (2026-04-01) 追加</div>

# $ cdk publish-assets <span class="unstable-tag">unstable</span>

<p style="margin-bottom: 2px;">CDKデプロイ用アセットをあらかじめAWSにアップロードするコマンド</p>

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: 0;">
<div style="width: 56%; flex: none;">
<img src="/publish-assets-diagram.jpg" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>synthした成果物を受け取ってpublishだけを担う</li>
<li>フェーズを分けると、デプロイジョブの責務がシンプルになり、CloudFormation の実行だけに集中できる</li>
</ul>
</div>
</div>

---

<!-- slide-id: s-f3ee7d499015041a -->
<div class="release-banner">v2.1120.0 (2026-04-29) 追加</div>

# $ cdk diagnose <span class="unstable-tag">unstable</span>

デプロイに失敗した原因を詳しく調査するコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: 4px;">
<div style="width: 50%; flex: none;">
<img src="/diagnose-final4.png" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>残ったリソースをもとに失敗の原因を深く調査する</li>
<li>利用するときは、デプロイ失敗してもロールバックさせないようにする</li>
</ul>
</div>
</div>


---

<!-- slide-id: s-31dafea028ec1752 -->
<div class="release-banner">v2.1120.0 (2026-04-29) 追加</div>

# $ cdk orphan <span class="unstable-tag">unstable</span>

リソースを消さずにスタックから切り離すコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: 4px;">
<div style="width: 50%; flex: none;">
<img src="/orphan-arch.png" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>中身は3回のデプロイ（参照を実値に置き換え → DeletionPolicy を Retain に → テンプレートから外す）</li>
<li>bootstrap v32 が必要</li>
</ul>
</div>
</div>


---

<!-- slide-id: s-72a87725b24b2d99 -->
<div class="release-banner">v2.1127.0 (2026-06-15) 追加</div>

# $ cdk validate <span class="unstable-tag">unstable</span>

CDKのソースコードを深く検証するコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: 4px;">
<div style="width: 43%; flex: none;">
<img src="/validate-diagram-v2.png" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>オフライン検証: synthしたテンプレートをvalidationプラグインで検証する。デフォルトで包括的な検証が行われ、cdk-nag (V3) や自作プラグインでも検証できる</li>
<li>オンライン検証: change setsを作って、CloudFormationのデプロイ前検証を行う</li>
<li>検証に失敗すると exit code 1 で落ちる</li>
</ul>
</div>
</div>


---

<!-- slide-id: s-718ef369a037abcf -->
<div class="release-banner">v2.1132.0 (2026-07-16) 追加</div>

# $ cdk lsp

CDKコードが作るリソースやポリシー違反の箇所を、コード上で確認できるようにするLanguage Serverを起動するコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: 4px;">
<div style="flex: 1;">
<ul>
<li>Language Server を stdio で起動する。接続するクライアント（VS Code 拡張など）は別途要る</li>
<li>機能は情報の取得がメイン</li>
<li>補完やリネームのような編集補助は無い</li>
</ul>
</div>
<div style="width: 47%; flex: none;">
<div class="feature-box" style="background: #101c2c; border-radius: 10px; padding: 14px 18px 16px;">
<div style="font-family: 'Fira Code', monospace; font-size: 0.92rem; color: #8fd0a8; margin-bottom: 8px;">$ cdk lsp --features</div>
<ul style="margin: 0; color: #d7e5f2;">
<li>Hover（解決済みプロパティ）</li>
<li>CodeLens（コンストラクトが作るリソース）</li>
<li>定義ジャンプ</li>
<li>Diagnostics（ポリシー違反と synth の失敗をコード箇所付きで返す）</li>
<li>ExecuteCommand</li>
<li>cdk/getConstructTree</li>
</ul>
</div>
</div>
</div>

---

<!-- slide-id: s-8fb5f769dabc739e -->
<div class="release-banner">v2.1147.0 (2026-10-30) 追加</div>

# $ cdk explore

実装中のCDKアプリの全体像をブラウザで閲覧できるコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: -6px;">
<div style="width: 41%; flex: none;">
<img src="/explore-labeled.jpg" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>AI や他の人が書いたソースのレビューで、ツリーで全体像をつかめる</li>
<li>コンストラクトのソースとテンプレートに、その場で降りていける</li>
<li>cdkd で見れないツリーの確認インタフェースになる</li>
</ul>
</div>
</div>

---

<!-- slide-id: s-e161b0dc266caef8 -->
<div class="release-banner">v2.1101.0 (2026-01-15) 追加</div>

# $ cdk init --project

プロジェクト名を指定して初期化する

- cdk init で作るプロジェクトの名前を指定できる（短縮形は -n）

---

<!-- slide-id: s-1e6cfcbc2ffedd43 -->
<div class="release-banner">v2.1141.0 (2026-09-09) 追加</div>

# $ cdk synth --watch

ファイル変更で再 synth する

- validate の --watch と違い、こちらは synth の回し直し
- lsp と重なるのは「編集結果をすぐ見たい」という体験の部分だけ

---

<!-- slide-id: s-a0a3b7902946f47d -->
<div class="release-banner">v2.1145.0 (2026-10-08) 追加</div>

# $ cdk diff --fail-on

どの変更で diff を失敗にするかを指定する

- 値は any-change / broadening（権限が広がる変更）/ destructive（置き換え・削除・orphan）/ never
- CI に入れておくと、想定外の変更で失敗にできる

<p style="margin-top: 10px;">→ CI で「データが消える変更だけ止める」ができる</p>

---

<!-- slide-id: s-4e1d691c92c1cec4 -->
<div class="release-banner">v2.1151.0 (2026-12-16) 追加</div>

# $ cdk diff --allow-change

想定内の変更を --fail-on の失敗から外す

- 毎回置き換わる AWS::ApiGateway::Deployment、Lambda のコード更新などが対象
- 変更自体はデプロイされる。失敗にならないだけ
- リソース種別・コンストラクトパス・プロパティ単位で指定でき、cdk.json の allowChange にも書ける

---

<!-- slide-id: s-54fbd72eb8769d59 -->
<div class="release-banner">v2.1110.0 (2026-03-09) 追加</div>

# $ cdk deploy --revert-drift

実リソースの状態をテンプレート定義に合わせ直す

- ドリフトはテンプレートに差分が出ないため、通常のデプロイでは戻せなかった
- 今あるドリフトを残す理由がなければ、revert して戻す使い方

<p style="margin-top: 10px;">→ 一時的に手動変更したものを、元に戻す操作も楽になる</p>

---

<!-- slide-id: s-7aab0fc5fd9ca277 -->
<div class="release-banner">v2.1145.0 (2026-10-08) 追加</div>

# $ cdk deploy --require-approval

どの変更で手動承認を求めるかを指定する

- =destructive は、置き換え・削除・orphan のときだけ承認を求める（2026年10月追加）
- ローカルからデプロイするとき用。CI では承認で止まるので、diff の --fail-on で落とす方が向く

<p style="margin-top: 10px;">→ AI エージェントのデプロイで、間違ってリソースを消させないための安全弁になる</p>

---

<!-- slide-id: s-8580b22368331808 -->
<div class="release-banner">v2.1151.0 (2026-12-16) 追加</div>

# $ cdk deploy --allow-change

想定内の変更は承認を求められないようにする

- diff の --allow-change と同じ免除リストの仕組み
- cdk.json の allowChange に書いた指定は、deploy にも効く

<p style="margin-top: 10px;">→ 毎回出る想定内の変更で、承認が止まらなくなる</p>

---

<!-- slide-id: s-b8bfb6323926cf19 -->
<div class="release-banner">v2.1112.0 (2026-03-18) 追加</div>

# $ cdk destroy --concurrency

複数スタックの destroy を並行実行する

- --concurrency N で同時実行数の上限を指定する（既定は1で、従来どおり逐次）
- 依存関係があるスタック同士は、依存を守って順序が保たれる

<p style="margin-top: 10px;">→ 検証環境の後片付けみたいに、消すだけのスタックが何十個も並んでいる場面で効く</p>

---

<!-- slide-id: s-ee4197ae8b00815b -->
<div class="release-banner">v2.1138.0 (2026-08-19) 追加</div>

# $ cdk import --notification-arns

import 時に通知先の ARN を指定できる

- スタック操作の通知先指定が、import にも広がった
- 他のコマンドの notification-arns と一緒に紹介する候補

---

<!-- slide-id: s-4e0f3d0b3ec5524f -->
<div class="release-banner">v2.1148.0 (2026-11-05) 追加</div>

# $ cdk bootstrap --permissions-boundary-all-roles

bootstrap で作る全ロールに権限境界を付ける

- 従来は CloudFormation 実行ロールのみ。全5ロール（CFn実行 / デプロイ / ファイル発行 / イメージ発行 / ルックアップ）に付く
- boundary 側の許可が不足していると、デプロイが失敗する

<p style="margin-top: 10px;">→ 組織で boundary 必須のアカウント向けに、付け忘れのロールが無くなる</p>

---

<!-- slide-id: s-bdfe65b8d0e9fae5 -->
<div class="release-banner">v2.1127.0 (2026-06-15) 追加</div>

# $ &#45;&#45;debug-app / &#45;&#45;debug-cli

旧 --debug を、アプリ側と CLI 側に分けた

- --debug-app はアプリ側（自分の CDK コードと synth まわり）、--debug-cli は CLI 本体の内部出力だけを出す
- --debug-cli には、プロセス終了をブロックするアクティブハンドルの表示も追加された（2026年9月）

<p style="margin-top: 10px;">→ 分かれていると、AI に調べさせるときも「アプリのバグか、ツールの問題か」を先に切り分けられる</p>

---

<!-- slide-id: s-1cef222264c1c14f -->
<div class="release-banner">v2.1129.0 (2026-07-01) 追加</div>

# $ &#45;&#45;express

express mode で実行する指定

- deploy のほか、destroy / bootstrap でも使える
- 仕組みの細部（どのリソースの安定化を待たないか）は README に記載が無く、確認中

---

<!-- slide-id: s-7b2e4c9a1f3d5e60 -->
# まとめ

- 新しいコマンドは publish-assets、diagnose、orphan、validate、lsp、explore の6つ
- オプションは init --project から --express まで12個

<div style="margin-top: 14px;"><Kogoe>※ publish-assets、diagnose、orphan、validate は、2026年12月時点ではまだ unstable 版です</Kogoe></div>
