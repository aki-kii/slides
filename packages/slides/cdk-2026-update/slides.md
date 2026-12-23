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

<div class="catalog-list catalog-commands">

- cdk publish-assets <span class="unstable-tag">unstable</span>
- cdk diagnose <span class="unstable-tag">unstable</span>
- cdk orphan <span class="unstable-tag">unstable</span>
- cdk validate <span class="unstable-tag">unstable</span>
- <span style="color: #b3bac2">cdk lsp</span> <span style="display: inline-block; vertical-align: middle; font-size: 0.55em; margin-left: 8px;">参考: <a href="https://dev.classmethod.jp/articles/cdk-lsp-release/" target="_blank">dev.classmethod.jp/articles/cdk-lsp-release</a><br><span style="visibility: hidden;">参考: </span><a href="https://eng.mates.education/blog/b-cdk-lsp/" target="_blank">eng.mates.education/blog/b-cdk-lsp</a></span>
- cdk explore

</div>

---

<!-- slide-id: s-0455496641ad185b -->
<div class="release-banner">v2.1116.0 (2026-04-01) 追加</div>

# $ cdk publish-assets <span class="unstable-tag">unstable</span>

<p style="margin-bottom: 2px;">CDKデプロイ用アセットをあらかじめAWSにアップロードするコマンド</p>

<div style="display: flex; gap: 20px; align-items: flex-start; margin-top: 0;">
<div style="width: 66%; flex: none;">
<img src="/publish-assets-diagram.svg" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>フェーズを分けると、デプロイは CloudFormation の実行だけになり、AWS CLI でもデプロイできる</li>
<li>デプロイに失敗しても、デプロイだけやり直せる</li>
</ul>
</div>
</div>

---

<!-- slide-id: s-f3ee7d499015041a -->
<div class="release-banner">v2.1120.0 (2026-04-29) 追加</div>

# $ cdk diagnose <span class="unstable-tag">unstable</span>

デプロイに失敗した原因を詳しく調査するコマンド

<div style="display: flex; gap: 20px; align-items: flex-start; margin-top: 4px;">
<div style="width: 66%; flex: none;">
<img src="/diagnose-large.svg" style="width: 100%; display: block;" />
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
<div style="width: 64%; flex: none;">
<img src="/orphan-ddb-v2.svg" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li>例: DynamoDB を Table から TableV2 に書き換えたい</li>
<li>そのままデプロイすると、テーブルが作り直しになる</li>
<li>① orphan で外す<br>② コードを書き換える<br>③ import で戻す</li>
</ul>
</div>
</div>


---

<!-- slide-id: s-72a87725b24b2d99 -->
<div class="release-banner">v2.1127.0 (2026-06-15) 追加</div>

# $ cdk validate <span class="unstable-tag">unstable</span>

CDKのソースコードを深く検証するコマンド

<div style="display: flex; gap: 20px; align-items: flex-start; margin-top: 4px;">
<div style="width: 58%; flex: none;">
<img src="/validate-diagram-v3.png" style="width: 100%; display: block;" />
</div>
<div style="flex: 1;">
<ul class="pane-list">
<li><strong>オフライン検証</strong><br>テンプレートをプラグインで検証<br>デフォルトで包括的にチェック<br>cdk-nag や自作も使える</li>
<li><strong>オンライン検証</strong><br>change set でデプロイ前検証</li>
<li>失敗すると exit code 1</li>
</ul>
</div>
</div>


---

<!-- slide-id: s-8fb5f769dabc739e -->
<div class="release-banner">v2.1147.0 (2026-10-30) 追加</div>

# $ cdk explore

実装中のCDKアプリの全体像をブラウザで閲覧できるコマンド

<div style="display: flex; gap: 28px; align-items: flex-start; margin-top: -14px;">
<div style="width: 51%; flex: none;">
<img src="/explore-voiceio-v3.jpg" style="width: 100%; display: block;" />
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

<!-- slide-id: s-catalog-options-2026 -->

# 追加されたオプション

<div style="display:flex; gap:1.5rem; margin-top:0; zoom:0.72;" class="catalog-list">
<div style="flex:1;">
<div class="catalog-group-block"><div class="catalog-group-name">init</div>
<ul>
<li><span style="color: #b3bac2">cdk init --project</span></li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">synth</div>
<ul>
<li>cdk synth --watch</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">diff</div>
<ul>
<li>cdk diff --fail-on</li>
<li>cdk diff --allow-change</li>
<li><span style="color: #b3bac2">cdk diff --change-set-name / --method</span></li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">deploy</div>
<ul>
<li>cdk deploy --revert-drift</li>
<li><span style="color: #b3bac2">cdk deploy --require-approval</span></li>
<li><span style="color: #b3bac2">cdk deploy --allow-change</span></li>
<li>cdk deploy --express</li>
<li><span style="color: #b3bac2">cdk deploy --method=execute-change-set</span></li>
</ul></div>
</div>
<div style="flex:1;">
<div class="catalog-group-block"><div class="catalog-group-name">validate</div>
<ul>
<li>cdk validate --watch</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">destroy</div>
<ul>
<li>cdk destroy --concurrency</li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">import</div>
<ul>
<li><span style="color: #b3bac2">cdk import --notification-arns</span></li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">bootstrap</div>
<ul>
<li><span style="color: #b3bac2">cdk bootstrap --permissions-boundary-all-roles</span></li>
</ul></div>
<div class="catalog-group-block"><div class="catalog-group-name">全体オプション</div>
<ul>
<li><span style="color: #b3bac2">--debug-app / --debug-cli</span></li>
<li><span style="color: #b3bac2">--region / --[no-]color</span></li>
</ul></div>
</div>
</div>
---

<!-- slide-id: s-1e6cfcbc2ffedd43 -->

# $ cdk synth / validate --watch

CDKソースを更新しながら、<br>テンプレートの変化や検証結果をすぐ確認させてくれるオプション

- `cdk synth --watch`：変更を検知して自動で synth する（v2.1141.0）
- `cdk validate --watch`：変更を検知して自動で検証し直す（v2.1134.0）
- エラーに書いている途中で気づける

---

<!-- slide-id: s-a0a3b7902946f47d -->
<div class="release-banner">v2.1145.0 (2026-10-08) 追加</div>

# $ cdk diff --fail-on

危ない変更があれば diff を失敗にしてくれるオプション

- **any-change**：どんな差分でも失敗
- **broadening**：権限が広がる変更で失敗
- **destructive**：リソースの置き換え・削除・orphan で失敗
- **never**：失敗にしない

<p style="margin-top: 16px;">CI に入れておくと、想定外の変更で失敗にできる</p>

---

<!-- slide-id: s-4e1d691c92c1cec4 -->
<div class="release-banner">v2.1151.0 (2026-12-16) 追加</div>

# $ cdk diff --allow-change

想定内の変更を `--fail-on` の失敗から外してくれるオプション

- 毎回置き換わる `AWS::ApiGateway::Deployment`、Lambda のコード更新などが対象
- リソース種別・コンストラクトパス・プロパティ単位で指定できる（cdk.json にも指定できる）

---

<!-- slide-id: s-54fbd72eb8769d59 -->
<div class="release-banner">v2.1110.0 (2026-03-09) 追加</div>

# $ cdk deploy --revert-drift

発生しているドリフトを、CloudFormation テンプレートの定義に戻してくれるオプション

- ドリフトが発生していても、ソースコードとテンプレートには差分が出ないため、通常のデプロイでは元に戻せなかった
- 一時的に発生させたドリフトを元に戻す、という使い方もできる
  - 例：EventBridge Scheduler の時刻を一時的に変更する

---

<!-- slide-id: s-b8bfb6323926cf19 -->
<div class="release-banner">v2.1112.0 (2026-03-18) 追加</div>

# $ cdk destroy --concurrency

複数スタックの destroy を並行で進めてくれるオプション

- `--concurrency N` で同時実行数の上限を指定する（既定は1で、従来どおり逐次）
- 依存関係があるスタック同士は、依存を守って順序が保たれる

<p style="margin-top: 10px;">→ 検証環境の後片付けみたいに、消すだけのスタックが何十個も並んでいる場面で効く</p>

---

<!-- slide-id: s-1cef222264c1c14f -->
<div class="release-banner">v2.1129.0 (2026-07-01) 追加</div>

# $ &#45;&#45;express

Express mode でデプロイの待ち時間を短くしてくれるオプション

<div style="line-height: 1.5; margin: 4px 0 10px;">
<code>cdk deploy --express</code><br>
<code>cdk destroy --express</code><br>
<code>cdk bootstrap --express</code>
</div>

- リソースの安定化を待たずに完了（最大4倍速）
- 自動ロールバックは既定で無効

---

<!-- slide-id: s-7b2e4c9a1f3d5e60 -->
# まとめ

<div style="display: flex; gap: 2rem; font-size: 0.95rem; line-height: 1.35;">
<div style="flex: 1;">
<div style="font-weight: 700; border-bottom: 2px solid var(--brand-deep); margin-bottom: 8px;">新しいコマンド</div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">cdk publish-assets</div><div>アップロードとデプロイを分ける</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">cdk diagnose</div><div>デプロイ失敗の原因を調べる</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">cdk orphan</div><div>リソースを残してスタックから外す</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">cdk validate</div><div>デプロイ前に問題を見つける</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">cdk explore</div><div>アプリの全体像をレビューする</div></div>
</div>
<div style="flex: 1;">
<div style="font-weight: 700; border-bottom: 2px solid var(--brand-deep); margin-bottom: 8px;">追加されたオプション</div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">synth --watch</div><div>テンプレートの変化をすぐ確認</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">diff --fail-on / --allow-change</div><div>危ない変更で失敗、想定内は除外</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">deploy --revert-drift</div><div>ドリフトを元に戻す</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">destroy --concurrency</div><div>スタックを並行で削除</div></div>
<div style="margin-bottom: 9px;"><div style="font-weight: 700; color: var(--brand-deep);">--express</div><div>安定化を待たずに完了</div></div>
</div>
</div>


---
layout: ending
---

# Thank You!

<div class="absolute right-8 bottom-8 flex flex-col items-center gap-2">
  <p style="color: rgba(255,255,255,0.8); font-size: 1rem; margin: 0;">＼ ご清聴ありがとうございました！ ／</p>
  <img src="/images/aboutme/eye-catch.png" class="h-36" />
</div>
