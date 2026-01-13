<html>
<body>
<!--StartFragment--><h1 data-start="69" data-end="93">dipper 全体構成（ASCII 構成図）</h1>
<p data-start="95" data-end="110">まずは <strong data-start="99" data-end="106">俯瞰図</strong> から。</p>
<pre class="overflow-visible! px-0!" data-start="112" data-end="1137"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>                systemd
                   │
                   ▼
            ┌─────────────┐
            │  dipper.sh  │  ← メイン（脳）
            └─────┬───────┘
                  │ </span><span><span class="hljs-number">30</span></span><span>秒周期
                  ▼
        ┌─────────────────────┐
        │   timer_select()     │
        │  (疑似スケジューラ)  │
        └─────┬───────┬───────┘
              │       │
   ┌──────────▼─┐ ┌───▼──────────┐
   │ </span><span><span class="hljs-keyword">update</span></span><span>判定 │ │ </span><span><span class="hljs-keyword">check</span></span><span>判定     │
   └─────┬──────┘ └────┬─────────┘
         │               │
         ▼               ▼
┌────────────────┐ ┌────────────────┐
│ dns_select.sh  │ │ dns_select.sh  │
│   </span><span><span class="hljs-keyword">update</span></span><span>       │ │   </span><span><span class="hljs-keyword">check</span></span><span>        │
└──────┬─────────┘ └──────┬─────────┘
       │                  │
       ▼                  ▼
┌──────────────┐  ┌─────────────────┐
│ MyDNS 更新   │  │ IP取得 </span><span><span class="hljs-operator">&amp;</span></span><span> 比較   │
└──────────────┘  └──────┬──────────┘
                          │
                          ▼
                ┌─────────────────┐
                │ DDNSサービス群  │
                │ MyDNS </span><span><span class="hljs-operator">/</span></span><span> CF 等   │
                └─────────────────┘
</span></span></code></div></div></pre>
<hr data-start="1139" data-end="1142">
<h2 data-start="1144" data-end="1158">役割を「一言」で言うと</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
要素 | 役割
-- | --
systemd | dipper を生かし続ける
dipper.sh | 判断しかしない脳
timer_select | 疑似スケジューラ
cache | 記憶（状態）
dns_select.sh | 実行担当
dns_service/* | 実処理

</div></div>
<hr data-start="1339" data-end="1342">
<h1 data-start="1344" data-end="1364">dipper.sh（脳）の中身を拡大</h1>
<pre class="overflow-visible! px-0!" data-start="1366" data-end="2068"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>┌─────────────────────────────┐
│          dipper</span><span><span class="hljs-selector-class">.sh</span></span><span>           │
├─────────────────────────────┤
│ config 読み込み              │
│  ├ default</span><span><span class="hljs-selector-class">.conf</span></span><span>              │
│  └ user</span><span><span class="hljs-selector-class">.conf</span></span><span>                 │
│                              │
│ 時間設定の正規化             │
│  ├ UPDATE_TIME               │
│  ├ DDNS_TIME                 │
│  ├ IP_CACHE_TIME             │
│  └ ERR_CHK_TIME              │
│                              │
│ </span><span><span class="hljs-built_in">dns_service_check</span></span><span>()          │
│  └ サービス定義ある？        │
│                              │
│ while true (</span><span><span class="hljs-number">30</span></span><span>秒)            │
│   └ </span><span><span class="hljs-built_in">timer_select</span></span><span>()           │
│        ├ update 判定         │
│        ├ ddns 判定           │
│        └ err_mail 判定       │
└─────────────────────────────┘
</span></span></code></div></div></pre>
<p data-start="2070" data-end="2079">👉 <strong data-start="2073" data-end="2079">重要</strong></p>
<ul data-start="2080" data-end="2157">
<li data-start="2080" data-end="2104">
<p data-start="2082" data-end="2104">dipper.sh は <strong data-start="2094" data-end="2104">IPを見ない</strong></p>
</li>
<li data-start="2105" data-end="2131">
<p data-start="2107" data-end="2131">dipper.sh は <strong data-start="2119" data-end="2131">DNSを叩かない</strong></p>
</li>
<li data-start="2132" data-end="2157">
<p data-start="2134" data-end="2157">dipper.sh は <strong data-start="2146" data-end="2157">判断しかしない</strong></p>
</li>
</ul>
<p data-start="2159" data-end="2172">これが「脳」と言った理由。</p>
<hr data-start="2174" data-end="2177">
<h1 data-start="2179" data-end="2195">疑似スケジューラ部分（核心）</h1>
<pre class="overflow-visible! px-0!" data-start="2197" data-end="2397"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>timer_select()
   │
   ├─ cache/time_check.sh
   │      │
   │      └─ 前回実行時刻との差分を見る
   │
   ├─ cache/event_can_start.sh
   │      │
   │      └─ 多重起動してない？
   │
   └─ dns_select.sh &amp;   ← 非同期実行
</span></span></code></div></div></pre>
<h3 data-start="2399" data-end="2407">ポイント</h3>
<ul data-start="2408" data-end="2458">
<li data-start="2408" data-end="2426">
<p data-start="2410" data-end="2426"><strong data-start="2410" data-end="2426">sleep に依存しない</strong></p>
</li>
<li data-start="2427" data-end="2442">
<p data-start="2429" data-end="2442"><strong data-start="2429" data-end="2442">前回実行時刻ベース</strong></p>
</li>
<li data-start="2443" data-end="2458">
<p data-start="2445" data-end="2458"><strong data-start="2445" data-end="2458">多少ズレても OK</strong></p>
</li>
</ul>
<p data-start="2460" data-end="2493">👉 cron/systemd timer を使わない理由がここ。</p>
<hr data-start="2495" data-end="2498">
<h1 data-start="2500" data-end="2522">cache ディレクトリの意味（超重要）</h1>
<pre class="overflow-visible! px-0!" data-start="2524" data-end="2621"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">cache</span></span><span>/
├ update_cache   ← 定期更新の状態
├ ddns_cache     ← IP変更検知の状態
├ err_mail       ← エラー通知制御
</span></span></code></div></div></pre>
<p data-start="2623" data-end="2637">各キャッシュの中身（概念）：</p>
<pre class="overflow-visible! px-0!" data-start="2639" data-end="2679"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">last_time: 1700000000</span></span><span>
</span><span><span class="hljs-section">pid: 12345</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2681" data-end="2704">👉 cache = <strong data-start="2692" data-end="2704">状態オブジェクト</strong></p>
<p data-start="2706" data-end="2709">これが</p>
<blockquote data-start="2711" data-end="2730">
<p data-start="2713" data-end="2730">Unix 的：状態はファイルに置け</p>
</blockquote>
<p data-start="2732" data-end="2736">の実体。</p>
<hr data-start="2738" data-end="2741">
<h1 data-start="2743" data-end="2762">dns_select.sh（手足）</h1>
<pre class="overflow-visible! px-0!" data-start="2764" data-end="2919"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>dns_select.sh MODE
   │
   ├ MODE</span><span><span class="hljs-operator">=</span></span><span><span class="hljs-keyword">update</span></span><span>
   │    └ 定期IP更新
   │
   ├ MODE</span><span><span class="hljs-operator">=</span></span><span><span class="hljs-keyword">check</span></span><span>
   │    └ IP取得 → 差分 → DDNS更新
   │
   └ MODE</span><span><span class="hljs-operator">=</span></span><span>err_mail
        └ メール送信
</span></span></code></div></div></pre>
<p data-start="2921" data-end="2937">dns_select.sh は：</p>
<ul data-start="2939" data-end="2972">
<li data-start="2939" data-end="2946">
<p data-start="2941" data-end="2946">判断しない</p>
</li>
<li data-start="2947" data-end="2958">
<p data-start="2949" data-end="2958">スケジュールしない</p>
</li>
<li data-start="2959" data-end="2972">
<p data-start="2961" data-end="2972">指示されたことだけやる</p>
</li>
</ul>
<p data-start="2974" data-end="2985">👉 <strong data-start="2977" data-end="2985">ワーカー</strong></p>
<hr data-start="2987" data-end="2990">
<h1 data-start="2992" data-end="3003">全体を一言で言うと</h1>
<pre class="overflow-visible! px-0!" data-start="3005" data-end="3160"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>dipper =

[ systemd ]
     ↓
[ 脳: dipper.sh ]
     ↓
[ 判断: 疑似スケジューラ ]
     ↓
[ 実行: dns_select.sh ]
     ↓
[ 実体: DDNSサービス ]
     ↓
[ 状態: cacheファイル ]
</span></span></code></div></div></pre>
<hr data-start="3162" data-end="3165">
<h2 data-start="3167" data-end="3185">なぜ「脳化している」と言ったか</h2>
<ul data-start="3187" data-end="3233">
<li data-start="3187" data-end="3233">
<p data-start="3189" data-end="3200">dipper.sh が</p>
<ul data-start="3203" data-end="3233">
<li data-start="3203" data-end="3207">
<p data-start="3205" data-end="3207">時間</p>
</li>
<li data-start="3210" data-end="3214">
<p data-start="3212" data-end="3214">状態</p>
</li>
<li data-start="3217" data-end="3223">
<p data-start="3219" data-end="3223">実行可否</p>
</li>
<li data-start="3226" data-end="3233">
<p data-start="3228" data-end="3233">エラー判断</p>
</li>
</ul>
</li>
</ul>
<p data-start="3235" data-end="3255">を <strong data-start="3237" data-end="3251">一手に引き受けている</strong> から。</p>
<p data-start="3257" data-end="3263">でも同時に：</p>
<ul data-start="3265" data-end="3293">
<li data-start="3265" data-end="3274">
<p data-start="3267" data-end="3274">実処理は外出し</p>
</li>
<li data-start="3275" data-end="3284">
<p data-start="3277" data-end="3284">状態はファイル</p>
</li>
<li data-start="3285" data-end="3293">
<p data-start="3287" data-end="3293">並列は最小限</p>
</li>
</ul>
<p data-start="3295" data-end="3308">👉 <strong data-start="3298" data-end="3308">ギリギリ健全</strong></p>
<hr data-start="3310" data-end="3313">
<h2 data-start="3315" data-end="3323"></h2><!--EndFragment-->
</body>
</html>