<h2>0. 設計思想（根幹）</h2>

<p>
dipper の設計において、最も重視しているのは
<strong>DDNS サーバー側に不要な負荷をかけないこと</strong>である。
</p>

<p>
多くの DDNS サービスは、ユーザーの善意と節度の上に成り立っている。
実際、MyDNS などでは数分おきに単純な更新スクリプトを実行しても、
問題にならない場合がほとんどである。
</p>

<p>
しかし、だからといって
<strong>「常に更新し続ける」ことが最善だとは考えていない。</strong>
</p>

<p>
DDNS を利用するユーザーにとって重要なのは、
</p>

<ul>
  <li>ダウンタイムをどこまで許容できるか</li>
  <li>どの程度の更新頻度が必要か</li>
</ul>

<p>
であり、その感覚はユーザーごとに大きく異なる。
</p>

<p>
dipper は、更新頻度を「固定された正解」として決めつけるのではなく、
<strong>ユーザー自身が直感的に調整できること</strong>を重視している。
</p>

<p>
そのため dipper では、
</p>

<ul>
  <li>不要な更新を避けるためのキャッシュ制御</li>
  <li>定期更新と変更検知の分離</li>
  <li>設定ファイルによる柔軟な周期指定</li>
</ul>

<p>
を採用し、DDNS サーバーへのアクセス回数を
<strong>必要最小限に抑える設計</strong>としている。
</p>

<p>
dipper は「最速」や「常時更新」を目指すツールではない。
</p>

<p>
<strong>
サービス提供者への配慮と、ユーザーの実用性のバランスを取ること。
</strong><br>
それが dipper の存在理由である。
</p>

<hr>

<h2>1. dipper とは何か</h2>

<p>
dipper は Bash で実装された DDNS クライアントである。
</p>

<p>
Bashはlinuxであれば大体標準で入っている。互換性が高く、またそこまで高機能ではない事が逆に扱いやすかったので採用している。
</p>

<p>
dipper の目的は「単に DDNS を更新すること」ではなく、
<strong>長期間動かしても壊れにくく、あとから設計を思い出せる DDNS クライアント</strong>
である。
</p>

<p>
そのため、最新技術や高度な抽象化よりも、
「直感的で Unix 的な設計」を最優先している。
</p>

<hr>

<h2>2. 基本方針（何をしないか）</h2>

<p>
dipper の設計は、「やること」よりも
<strong>「やらないこと」</strong>を先に決めている。
</p>

<ul>
  <li>cron を使わない</li>
  <li>systemd timer を使わない</li>
  <li>常駐デーモンとして状態をメモリに持たない</li>
  <li>完璧な自動化を目指さない</li>
</ul>

<p>
これらは制限ではなく、設計を単純に保つための選択である。
</p>

<hr>

<h2>3. 疑似スケジューラという考え方（cron を使わない理由）</h2>

<p>
dipper は cron や systemd timer の代わりに、
<strong>疑似スケジューラ方式</strong>を採用している。
</p>

<p>
30秒程度のループを常に回し、
各処理が「実行すべきタイミングかどうか」を
キャッシュファイルの時刻で判断する。
</p>

<p>
この方式は、
<strong>「不要な更新を避ける」という根幹思想を
コードレベルで実現するための仕組み</strong>である。
</p>

<hr>

<h2>4. 状態管理をファイルで行う理由</h2>

<p>
dipper は、状態をメモリではなく
<strong>ファイル（cache）で管理</strong>する。
</p>

<p>
これは DDNS へのアクセス頻度を
「見える形」で制御するための設計である。
</p>

<ul>
  <li>前回更新時刻</li>
  <li>チェック実行時刻</li>
  <li>エラー発生履歴</li>
</ul>

<p>
これらをファイルとして保持することで、
不要な更新や再試行を防いでいる。
</p>

<hr>

<h2>5. ファイル構成と責務分離</h2>
<pre>
dipper/
├─ bin/
│  ├─ dipper.sh              # 全体制御・疑似スケジューラ
│  ├─ dns_select.sh          # DDNS 処理振り分け
│  ├─ time_check.sh          # 時間変換/丸め
│  ├─ err_message.sh         # エラーログ出力（logger）
│  ├─ ip_check.sh            # IP取得
│  ├─ cache/                 # キャッシュ操作ロジック
│  │  ├─ initial.sh          # cache初期化
│  │  ├─ time_check.sh       # cacheの時間ゲート
│  │  ├─ reset.sh            # cacheリセット（Count等）
│  │  └─ count.sh            # cache記録（通知用）
│  ├─ dns_service/           # 各DDNSサービス用処理
│  │  ├─ mydns.sh
│  │  └─ cloudflare.sh
│  └─ mail/
│     └─ sending.sh          # メール送信処理
├─ cache/                    # 実行状態データ
│  ├─ ddns_cache             # ddns処理の実行状態データ
│  ├─ err_mail               # err_mailの実行状態データ
│  ├─ ip_cache               # 判断用IPアドレスデータ
│  └─ update_cache           # 定期実行状態データ
├─ config/
│  ├─ default.conf           # ユーザー設定の為のテンプレート
│  └─ user.conf              # 設定ファイル（ユーザーがdefault.confをコピーして作成）
└─ systemd/
   └─ dipper.service
</pre>

<p>
構成を見るだけで「どこで何が起きているか」が分かることを重視している。
</p>

<hr>

<h2>6. 多重起動問題と強化PID方式</h2>

<p>
dipper は非同期実行を多用するため、
多重起動防止が必須である。
</p>

<p>
そのため、
<strong>強化PID方式（event_lock）</strong>を採用している。
</p>

<ul>
  <li>PID を cache に保存</li>
  <li>kill -0 による生存確認</li>
  <li>ps / /proc によるコマンド照合</li>
</ul>

<p>
これもまた、
<strong>不要な処理・不要なアクセスを発生させない</strong>
ための設計である。
</p>

<hr>

<h2>7. install.sh の設計思想</h2>

<p>
install.sh もまた、
「安全に・確実に・想定外を起こさない」
ことを重視している。
</p>

<ul>
  <li>Linux + systemd + /proc 前提</li>
  <li>SELinux 有効環境では restorecon を考慮</li>
  <li>対象外環境では無理にインストールしない</li>
  <li>tmp 展開による実行ディレクトリ非依存</li>
  <li>DIPPER_REF による検証用インストール</li>
例 ↓
<pre><code>DIPPER_REF=main ./install.sh
</pre></code>

</ul>

<hr>

<h2>8. 実機デバッグを最優先する理由</h2>

<p>
dipper の最終判断基準は、常に実機ログである。
</p>

<p>
DDNS・systemd・SELinux・ネットワークは、
机上では完全に再現できない。
</p>

<hr>

<h2>9. 完璧な設計を目指さない理由</h2>

<p>
dipper は成長する設計を前提としている。
</p>

<p>
未完成でも本番で使えること、
そして後から「なぜこうしたか」を思い出せることを重視している。
</p>

<hr>

<h2>10. この設計で得られたもの</h2>

<ul>
  <li>DDNS サーバーへの不要な負荷を避けられる</li>
  <li>長期運用で壊れにくい</li>
  <li>状態が可視化されている</li>
  <li>設計を思い出せる</li>
</ul>

<p>
dipper は「賢いツール」ではなく、
<strong>信頼できる相棒</strong>であることを目指している。
</p>
<p>
本ドキュメントは設計思想を共有するためのものであり、
具体的な開発手順や運用ルールは別ドキュメントに委ねる。
</p>