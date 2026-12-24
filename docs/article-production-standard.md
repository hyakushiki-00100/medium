# 記事制作標準（ボリューム・構成・カバー）

禅語シリーズで実証した制作標準。新記事はこの基準に揃える。
執筆方針の全体像は [`../.claude/agents/article-writer.md`](../.claude/agents/article-writer.md)、
非交渉の品質基準は `CLAUDE.md` を参照。

> ⚠️ **適用範囲**: 本ドキュメントは禅宗（中国禅・日本の臨済宗/曹洞宗）由来の語を扱う**禅語シリーズ**を
> 前提に書かれている。禅語シリーズ以外（例: 天台宗・浄土宗など禅宗に限らない仏教の言葉を扱う
> **仏教語シリーズ**）は、ペルソナ・ボリューム目安・構成の型・史実性への誠実な姿勢はそのまま踏襲しつつ、
> カバーのラベル文言・アクセントカラーは**シリーズごとに差別化**する
> （`tools/build_covers.py` の `BUDDHIST_ACCENT_COLOR` / `JOBS_BUDDHIST` を参照。カバー画像仕様の節も参照）。
> シリーズの切り分けと経緯は [`../articles/tag-tracker.md`](../articles/tag-tracker.md) の
> 「仏教語シリーズ」節、[`../articles/note/README.md`](../articles/note/README.md) の同節を参照。

> ⚠️ 内部運用ドキュメント。確からしさが不確かな項目は「要確認/未検証」と明示する。
> ただし**記事本文には確信度ラベルを残さない**（読者向けは地の文で表現）。

## 話者ペルソナと語彙（英語・日本語 共通・最優先）

記事の語り手は、次の一貫したペルソナとして書く。**英語も日本語も、このペルソナが選ぶ語彙で書く。**

- **話者ペルソナ**: 40 代の男性、英語ネイティブ、高所得・高学歴。広く読書し複数分野に通じた、洗練された professional。知的だが衒学的（見せびらかし）でない。落ち着いた自信。
- **英語（Medium）**: 日本語を訳さない。**ネイティブが実際に使う語彙・イディオム・リズムで直接書く**（translationese を排除）。
  教養ある大人の register——精確・抑制的・簡潔。硬い逐語訳構文、和文脈の直訳、不自然なコロケーションを避ける。
  比喩・文化的言及は西洋の読者にそのまま通じるものを選ぶ。
- **日本語（note）**: 同じペルソナの感覚で語彙を選ぶ。**教養ある落ち着いた知的な文体。** ただし note の可読性（短い段落）は維持。
  稚拙な言い回しも、英語からの直訳臭も避ける。
  **em dash（——）を多用しない。** 英語版のリズム（`—…—` で挟む同格・言い換え）をそのまま日本語に持ち込むと
  翻訳調で読みにくくなる。読点・括弧（　）・文の分割（。で切る）に置き換える。目安は1記事あたり2〜3箇所まで。
- **翻訳臭の具体的なチェックポイント**（kissako-ja.md の「カテゴリー」指摘（2026-08-08）から追加）:
  - **不要なカタカナ借用語を使わない。** 英単語をそのままカタカナに置き換えただけの語（例:「カテゴリー」）は、
    同じ概念を指す和語・漢語がすでに本文にあるなら特に浮く。1本の記事の中で同じ概念に複数の語（例:
    「型」と「カテゴリー」）を使い分けない。書き終えたら、その記事で最も多く使っている具体語（型・仕分け・
    レッテル 等）に統一し直す。
  - **直訳臭のあるコロケーションを避ける。** 「調整を拒む」（refuse the calibration の逐語訳）、「劇的な形で」
    （in dramatic fashion の逐語訳）、「基本的なもてなし」（basic hospitality の逐語訳）のような、英語の
    語順・修飾関係をそのまま持ち込んだ組み合わせは、日本語として不自然でも意味は通ってしまうため見逃しやすい。
    声に出して読み、和語として自然かを確認する。
  - **英語の体言止め・断片文をそのまま日本語の述語なし文にしない。** 英語のリズム重視の断片（"a ten-year
    veteran doing X, a new hire who's done it elsewhere" 型）を、動詞を欠いた日本語の羅列に変換すると
    翻訳調になる。日本語では述語を補って自然な文にする。
  - **英語の時間表現・二重否定をそのまま置き換えない。**（kufu-ja.md「カンフーが午後ひとつで身につく小技
    だなどとは思っていません」の指摘・2026-09-07）。EN "Nobody who has actually trained thinks kung fu
    is a trick you learn in an afternoon" を、① "in an afternoon" → 「午後ひとつで」のような**非慣用的な
    時間表現**（日本語では「一朝一夕で」「一日や二日で」等の慣用句を使う）、② "Nobody thinks X" の否定を
    「〜だなどとは思っていません」のような**伝聞・断定・否定を多重に重ねた構文**、のどちらの形であれ
    そのまま持ち込むと不自然になる。可能な限り**肯定形の知識文**（「〜だと知っています」「〜だと分かって
    います」）に組み替える。
  - EN を書き終えたあとに JA を書く場合でも、**EN の文を頭の中で置き換えながら訳さない。** 同じ事実・同じ
    ビートを、日本語のネイティブが最初から日本語で考えたときの語順・語彙で書き直す。仕上げに一度、
    通しで音読して「翻訳された文章」に聞こえないか確認する（EN 側の QA 観点と対になる確認）。
- **共通の土台（不変）**: CLAUDE.md の Voice（calm / practical / secular、二人称 "you"、誇大・神秘化・恐怖訴求をしない）は維持。
  本ペルソナはその範囲内での register 指定であり、上書きではない。

> 検証観点（QA）: EN は「翻訳された文章」に読めないか（translationese の兆候＝逐語的な接続、不自然な語順、和製比喩）。
> 日英とも、40 代・高学歴ネイティブが書いたと感じられる語彙選択になっているか。

> **オーナーからの再指摘（2026-09-05）**: note 版の日本語がまだ不自然（翻訳調）との指摘。上記チェックリストは
> 存在するだけでは不十分で、**執筆直後に必ず全文を音読確認**し、EN の構文・語順を頭の中で置き換えただけの
> 箇所（否定→肯定の転換文、体言止めの断片、EN のリズムをそのまま持ち込んだ接続）を洗い出してから確定させる。
> 「fact-checker のチェック項目に入っていないから素通りする」ことがないよう、**執筆者自身の自己レビューとして
> 独立に実施する**（fact-checker は史実性が主眼で、日本語の自然さそのものは主目的ではないため）。

> ⚠️ **2026-09-26 追記**: 上記の自己レビューだけでは止まらなかった（mosshoseki「握力より長生きした会議」、
> seiten 初稿・反映版）。JA の自然さについては [`ja-naturalness-prevention.md`](ja-naturalness-prevention.md)
> を唯一の出典とし、EN を見ない `ja-reader` による通読を標準制作フローに組み込んだ（下記 5b）。

## 脚注スタイル（人名・用語の付随情報）（オーナー指示・2026-08-13〜）

人名・書名の**読み仮名・生没年・成立年・用語の定義**など、地の文の理解に必須でない付随情報は、
本文中に丸括弧で埋め込まず、**脚注に切り出す**。mu（無字）で導入、以降の新規記事から標準。

- **EN**: 本文には上付き数字（¹²³…Unicode）だけを付す。例: `Zhaozhou Congshen¹`。
  記事末尾、`---` の直後・Sources 行の直前に脚注リストを置く。例:
  ```
  ¹ Zhaozhou Congshen (趙州従諗): 778–897.
  ² Wumen Huikai (無門慧開): 1183–1260.
  ```
- **JA**: 本文には全角アスタリスク＋番号（＊1＊2…）を付す。例: `趙州従諗＊1`。
  水平線（──────────）の直後・「主な参考」行の直前に脚注リストを置く。**脚注本文には読み仮名だけでなく
  元の漢字も必ず併記する**（オーナー指示・2026-08-13）。例:
  ```
  ＊1 趙州従諗(じょうしゅうじゅうしん)。778〜897年。
  ＊3 無門関(むもんかん)。
  ```
- **本文に残すか脚注に送るかの判断基準**: その数字・読みが**その文自体の論旨に使われているか**で判断する。
  例えば「A は B より◯年古い」という比較そのものが論旨なら、比較に必要な数字は本文に残し、
  読み仮名や重複する属性だけを脚注に送る（mu-en の "compiled decades before Wumen's case" のように、
  比較の結論は地の文に残し、生没年の実数値だけを脚注に落とす）。単なる人物特定のための生没年・読み仮名は
  丸ごと脚注へ。
- Sources／主な参考 の引用文自体はこれまで通り本文末尾の別ブロックに残す（脚注ブロックとは別）。
- **既存の公開済み・未公開記事は遡って変更しない**（mu 以降の新規記事にのみ適用）。

## 見出しの使い回しを避ける（EN・JA 共通）

「Where this lands at work」「仕事で刺さる瞬間」のような**定型見出しを毎回使い回さない**。
シリーズを通して読む読者に「またこの型か」と気づかれ、記事ごとの切り口の独自性を薄める。

- **各記事の見出しは、その記事固有の核心語・比喩から作る**（例: kankyakka なら「足元」、byojoshin なら「向かう」）。
- 執筆前に既存記事の見出し一覧をざっと確認し（`grep -n "^## " articles/medium/*.md`）、既出の言い回しと重複していないか確かめる。
- ビートの役割（仕事への応用・内面への応用・史実性の断り 等）は共通でよいが、**見出しの文言は記事ごとに変える**。

## 定型文の使い回しを避ける（センテンス単位・EN/JA 共通）（2026-08-15〜）

見出しだけでなく、**ビートの導入・締めに使う一文の構文そのもの**が記事をまたいで無意識に使い回され、
複数回の Opus 精査・オーナー確認で繰り返し指摘されている。執筆前・執筆後にこのリストと照合し、
新しい記事で同じ構文を使っていないか確認する。見つかったパターンは追記していくこと。

**EN — 確認済みの使い回し（3 記事以上で発生）**:
- `"[Teacher] never told [X]..."` を締めのビートで使う（anjin / hogejaku / kyogen / muichimotsu）。
- 文頭 `"Worth being honest/precise about..."` など、史実性ビートを `Worth ~ing` で始める（anjin / baishijukuya /
  hogejaku / ichigoichie / ichigu / katsu / kissako / masangin / muichimotsu の 9 本）。
- `"None of this argues for X. It argues for checking whether Y"` / `"None of this is an argument for/against X.
  It's a distinction between..."`（kankyakka / kissako / muichimotsu / mukudoku / sekishu / shujinko の変種を含め
  fumaiinga / mukanjo / nittensuishu / shoakumakusa / unsuihansai / kyukyoryutan にも拡大、計12本）。
  記事横断で極めて高頻度のため、新規記事では「None of this...」型の開始を避け、肯定文で書き切ることを徹底する。
- `"Turned inward," / "Turned toward yourself," / "Turned on yourself,"` を内面ビートの書き出しに使う
  （muichimotsu / kissako / baishijukuya）。
- 由来ビートを `"The teacher was X, a disciple of Y..."` で始める（fusaku / kissako / masangin / daichi / kanto）。
- `"There's a version of this..."` を内面ビートの書き出しに使う（byojoshin / ichigoichie / ichigu / kankyakka /
  kissako / mukudoku）。
  ⚠️ **2026-09-19 fact-checker(Opus)がmosshosekiの精査で実測**: `"There's a ~"` で内面ビートを開始する型は、
  上記6本に加えてanjin/fusaku/genkan/ichigoichie/ichigu(2箇所)/kankyakka/kissako/kyogen/kyokasuigetsu/
  masangin(2箇所)/mukudoku/sekishu/shoakumakusa/shujinko/unsuihansaiを含め**記事横断で17本**に達しており、
  mosshosekiが18本目衝突になるところを検知・回避した（「Closer to home, ...」等の言い換えも「The same」型と
  機能的に同じメタな橋渡し文のため不可、「An answer produced because...」のように内容から直接書き出す形に
  変更）。**新規記事では `"There's a"` を内面ビートの書き出しに使わないことを徹底する。**
- `"The same [名詞] runs/shows up"` 型（"The same trick runs privately"〈daichi〉/ "The same refusal shows up"〈hakuju〉/
  "the same pull shows up"〈masangin〉/ "The same pressure runs privately"〈mu〉/ "The same habit runs inward"
  〈muinoshinnin・nichinichi〉/ "The same pattern shows up"〈senpatsu〉の7本、santon で
  「The same gap shows up at the end of an ordinary day」として8本目衝突をfact-checker(Opus)が検知・回避
  =2026-09-15、「Evenings do this too.」に変更）。
- 見出し `"## What ..."` 型の記事横断での飽和（20本超）。個別の `"What [X] actually [Y]"` だけでなく
  `"## What"` 全体が主要テンプレ化している。tokusantakuhatsu で `"## What Deshan did with that"` を
  `"## Deshan sends for him"` に変更（2026-08-27）。新規記事では `## What` 見出しを増やさない方向を意識する。
- 見出し `"## The/A [名詞] that/who [動詞]"` 型（"The answer that trapped him" / "The shout that cut through
  thinking" / "The record that refuses to elaborate" 等、mosshosekiのfact-checker(Opus)精査で**26本以上**と
  実測・2026-09-19）。`## What` `## Where` `## Two` `## The version` と同様、記事横断で最も飽和した型の一つ。
  新規記事では増やさない方向を意識し、可能なら記事固有の名詞・比喩を主語に立てる構文に寄せる。
  seiten で執筆直後の自己チェックにより「An evening judged against what it was supposed to be」に
  改題した見出しがこの型に近づいていたが、内容を主語に立てる構文で回避。最終稿には「A queen who trusted
  her eyes over the reports」の1本のみ残り、単発は許容範囲としてそのまま採用（2026-09-25）。
- `"There's a private version/edition/shape of..."` を内面ビートの書き出しに使う（mukudoku / sekishu / nittensuishu）。
  nittensuishu で検知・回避（2026-08-27、内容を直接書き出す形に変更）。
- 見出し `"What [X] actually [Y]"` 型（masangin / muichimotsu / ukiseikou）。
- 見出し `"The [名詞] you [動詞] yourself"` 型（katsu「The shout you give yourself」/ mu「The certainty you
  manufacture for yourself」/ mukudoku「The ledger you keep on yourself」）。
- 見出し `"A caveat about the record"` 系（hogejaku / katsu / kissako / muichimotsu で衝突歴あり）。
- 見出し `"[名詞] nobody/no one [動詞]"` 型（"A challenge nobody in the room could answer" / "The fire nobody else could see" /
  "A private ledger nobody would ever contest" / "The record nobody asked to see" の4本）。
  tokusantakuhatsu で検知・回避（2026-08-27、"An unexpected verdict" に変更）。heichuga で執筆直後の自己チェックにより
  5本目衝突（"The constraint no one checked"）を検知・回避（2026-09-13、"Three walls, arriving as one mandate" に変更）。
- 見出し `"## Where ..."` 型の記事横断での飽和（16本目衝突を検知）。tairokinpu で
  `"## Where the explaining usually starts"` を `"## What gets built on top of a plain fact"` に変更
  （fact-checker(Opus)の指摘・2026-08-27）。`"## What"` 型と同様、新規記事では増やさない方向を意識する。
- 史実性ビートの締め `"What's certain is that ... [N] hundred years ..."`（bashoan / hifuhiban）。
  fact-checker（Opus）で検知・回避（2026-08-17）。
- 見出し `"## Two ..."` 型の記事横断での飽和（10本目衝突を検知）。aisatsu で
  `"## Two characters that both mean..."` を `"## Contact, not conversation"` に変更
  （fact-checker(Opus)の指摘・2026-09-05）。`"## What"` `"## Where"` 型と同様、新規記事では増やさない方向を意識する。
  ginwan で執筆直後の自己チェックにより「Two more answers, and a teacher who needed nothing else」の
  10本目衝突を検知・回避（2026-09-17、「A pair of earlier answers, and a teacher who needed nothing else」に変更）。
- 見出し `"## The version ..."` 型（"The version you're still holding at arm's length" /
  "The version with nothing to show for it" / "The version with no one else in the room" の3本、
  aisatsu の4本目衝突で検知・回避=2026-09-05）。
- **結びのビートで登場人物の言動を過去形で順に並べ直し(「A は…、B は…、C は…」)、最後に控えめな解釈の一文で締める型**
  （renge「One plain way to take it, at least, is this:」/ kosetsu / gyuka「Whatever else the case means, it points at…」/
  kanba「The case leaves its puzzle where Xuanjue found it:」/ shimon の5本。JA も「素直な読み方の一つとして、少なくともこう言えるでしょう」
  が renge・kosetsu で完全一致）。2026-12-18 fact-checker(Opus)が kanba・gyuka の精査で検知。新規記事では人物を並べ直さず、
  **一つの具体的な場面・像で終える**（例: kanba「趙州が訪ねた翌朝の道」、gyuka「このたとえ話を最初に聞いたのは、あと少しのところまで来ていた人」）。
- **結びを `"Picture the …"` / 「〜を思い浮かべてみてください」で始める型**（kanba / saigyu / hanzu で3本連続。2026-12-22
  fact-checker(Opus)が hanzu で検知・回避し「Noon at the hall.」「昼どきの僧堂。」と場面から直接書き出す形に変更）。
  一つの場面で終える場合も、命令文で始めず場面そのものから書き出す。
- 由来ビートの骨組み `"The Zutangji of 952 [動詞]… The Jingde record of 1004 has…"`（saigyu / kosetsu / hanzu、kanba・toshu も近い）。
  書名と年を主語に並べる構文を続けない（hanzu で「いちばん古い章に、もう出てきます」型に変更）。
- 文化的具体物ビートの見出し `"## [人名]'s [名詞]"` 型（Babette's dinner / Andersen's swan / Lincoln's open hours / Pascal's long letter /
  Thoreau's saunterer / Montaigne's last page / Zhaozhou's bridge / Darwin's golden rule の8本。2026-12-23 fact-checker(Opus)が tenpei で検知・回避し
  「A habit of writing down the objections」に変更）。内容を表す名詞句にする。
- 文頭 `"Most people ..."`（anjin / joju ×2 / kasui ×2 / kissako / kohin / senpatsu の8本、
  aisatsu で検知・回避=2026-09-05）。ビート冒頭でこの構文を多用しないこと。

**JA — 確認済みの使い回し**:
- `「〜ではありません。むしろ、〜」`（英語の "It's not X. It's Y" の直訳的パターン）を転換の一文に使う
  （kyogen / kyokasuigetsu / masangin / muichimotsu / nengemisho の 5 本、houu・un にも緩い変種あり）。
  kanto でオーナーから指摘（2026-08-15）。代わりに、同じ転換を「〜であれば、ここで終わっていたはずです。
  実際に続くのは〜だからです」のような、否定→肯定ではない構文で表現する。
- `「彼は…必要がなかったのです。」` 系の結び（kissako / muichimotsu / baishijukuya）。
- 由来ビートの書き出し `「答えたのは X＊1。〜の弟子(法嗣)で」` / `「この言葉を語った師は X＊1。〜の弟子であり」`
  型（kanto / nichinichi / muinoshinnin / daichi の 4 本）。mukansho で検知・回避（2026-08-17）。
- 内面ビートの見出し `「自分自身に〜」` 型（mu「自分自身に対して作り出す確信」/ mukudoku「自分自身につける帳簿」/
  muinoshinnin「自分自身に、こっそり割り当てている位」の 3 本）。mukansho で検知・回避（2026-08-17）。
- `「だからといって、〜わけではありません」`型（"None of this..."のJA版）。fusaku / joju / muinoshinnin の3本に加え
  kyukyoryutan で4本目を検知・回避（2026-08-27）。新規記事では避け、肯定文で書き切ることを徹底する。
- 結びの文末 `「〜ただけでした。」`（kanto / daichi / nichinichi / anjin / hifuhiban の 5 本）。
  fact-checker（Opus）で検知・回避（2026-08-17）。
- 内面ビートの書き出し `「同じ[名詞]は、もっと個人的な場面にも{現れます/起こります/働きます/姿を現します}」`型
  （bashoan / daichi / kanto / mu / mukanjo の 5 本）。nittensuishu・tokusantakuhatsu・kyukyoryutan で
  検知・回避（2026-08-27、メタな前置きの一文を削除し内容を直接書き出す形に変更。7本目衝突）。
  **記事横断で7本に達しているため、新規記事ではこの構文を完全に避け、内容から直接書き出すことを徹底する。**
  ginwan で「同じことは、もっと小さな規模でも起きています」として8本目衝突をfact-checker(Opus)が検知・回避
  （2026-09-17、メタな前置きを削除し「人に気づかれる落ち着きと、実際に支えている落ち着きの違いです」から
  直接書き出す形に変更）。EN側も対応するメタな前置き「This plays out at a smaller scale too」を検知・回避
  し、内面ビートの内容から直接書き出す形に変更。
- 見出し `「誰も/誰の〜」`型の**記事横断での多用**（「誰も獲得する必要のなかった位」「誰も答えられなかった問い」
  「誰もいない部屋での、もうひとつの隻手」「誰も見ていない場所で」「誰も求めていない報告」「誰のためでもない帳簿」
  の6本）。1記事内では1本までという運用だったが、記事横断でも既に6本に達しており新規記事では**極力避ける**。
  tokusantakuhatsu で検知・回避（2026-08-27、「思いがけない方向から来た評」に変更）。heichuga でも執筆直後の
  自己チェックにより「誰も同意していなかった制約」を検知・回避（2026-09-13、「三つの壁が、ひとつの命令として
  降ってくるとき」に変更）。mosshoseki でfact-checker(Opus)が9本目衝突（内面ビート書き出し「もっと身近な場所にも、
  同じ隔たりがあります」）を検知（2026-09-19、メタな前置きを削除し「『これが分かっている人ならこう言うはずだ』
  という理由で組み立てられた答えと…」から直接書き出す形に変更）。seiten でも執筆直後の自己チェック・
  fact-checker(Opus)双方が「似たようなことは、たった一晩の中でも起こります。」という10本目相当の衝突を検知
  （2026-09-25、内面ビートの冒頭からこの一文を削除し「夕食も、電話も、一人で過ごす静かな時間も…」から
  直接書き出す形に変更。コミット前に検知・修正したためカウントは9本のまま据え置き）。

見出しと同様、**執筆前に `grep -n "^## " articles/medium/*.md` に加えて、上記のセンテンス断片で
`grep` して既出でないか確認する**（例: `grep -rn "Worth being" articles/medium/*.md`）。
それでも書いてしまった場合は、Opus 精査やオーナー確認を待たず自分で検知し、書き直すこと
（このセッションでは複数記事で執筆直後の自己チェックにより実際に検知・修正できている）。

## 標準制作フロー（着手指示で一気通貫・自動実行）

「次のネタ〈禅語〉で着手」等の指示を受けたら、以下を**まとめて自動実行**する（各ステップで逐一確認を取らない）。

1. **執筆(英語＋日本語)** — 英語=Medium(`articles/medium/<slug>-en.md`)、日本語=note(`articles/note/<slug>-ja.md`)。
   8ビート構成・史実性の誠実な明記・**確信度ラベルゼロ**。語数/字数は**コードで検証**(EN ~720–750 words / JA ~1,900–2,100 字)。
   **語彙・文体は上記「話者ペルソナ」に従う**(EN は日本語の翻訳ではなくネイティブの語彙で直接執筆＝translationese 排除)。
   ⚠️ **執筆前の原典調査(2026-12-10 追記)**: 「この書には主人公の章が無い」と書く前に、**法諱(例: 光祚)・地名・寺名・諡号のすべてで目録と本文を検索**し、**主人公自身の語録(古尊宿語録所収など)とその序跋の年記**も確かめる。地名を変えた章題(renge: 天聖広灯録の「復州崇勝院光祚禪師」)や主人公の語録(daizui: 序1105年の大隋語録)を見落とし、「初出」を誤った例が続いたため。fact-checker の検索規則(`.claude/agents/fact-checker.md`)を執筆者も同じように適用する。
   **Medium 版 front matter には `title` に加えて `subtitle` も生成する**(2026-08-13〜)。
   このシリーズのタイトルは「フック文(1〜2文)。The Zen Word/Story/Koan/Rule/Answer "X" (漢字).」という型が定着しているため、
   後半の識別部分(`The Zen ... "X" (漢字).`)を `subtitle` フィールドに切り出す。Medium 投稿時は Title 欄に `title` からその末尾の
   識別部分を除いたフック文のみ、Subtitle 欄に `subtitle` フィールドの値をそのまま貼る。識別部分が無い変則タイトル(コロン区切り等)は、
   コロン/ダッシュの前後で機械的に分割してよい。過去記事(anjin まで)は `subtitle` フィールドを追記済み。

   **抽象的な洞察型タイトルを使う場合、`subtitle` を単なる識別部分の繰り返しにしない**（オーナー指摘・2026-08-27）。
   洞察型は Title 欄が短い分、Subtitle 欄（Medium では比較的長い文章を表示できる）が余ってしまう。
   場面描写型のときに Title 欄へ書いていた「具体的な場面・出来事」の一文を、代わりに Subtitle 欄に回し、
   末尾に識別部分(`The Zen ... "X" (漢字).`)を付ける。

   ⚠️ **Medium の Subtitle 欄は 140 字が上限**（実測・2026-08-27。tokusantakuhatsu で最初の案が
   152字あり、オーナーの投稿画面で識別部分ごと切り捨てられる事故が発生）。場面の要約＋識別部分を
   両方入れると簡単に超えるため、**執筆後に必ずコードで確認する**:
   ```bash
   python3 -c "import re;t=open('article-en.md').read();m=re.search(r'^subtitle: \"(.+)\"',t,re.M);s=m.group(1).replace('\\\\\"','\"');print(len(s))"
   ```
   140字に収まらない場合は、場面描写の一文を削り込む（識別部分は削らない）。例（tokusantakuhatsu、130字）:
   - `title`: "Not Arguing Back Is the Easy Half. The Zen Koan \"Tokusan Takuhatsu\" (徳山托鉢)."
     → Medium Title 欄には "Not Arguing Back Is the Easy Half."
   - `subtitle`: "He went to dinner early. When questioned, he said nothing — and that still wasn't enough.
     The Zen Koan \"Tokusan Takuhatsu\" (徳山托鉢)."
     → Medium Subtitle 欄にはこの全文（場面の要約＋識別部分）
   ⚠️ **場面描写型でも Title 欄には1文(ビート1)だけを入れる**（2026-09-16、オーナーがMedium投稿画面の
   「Story preview」カードのスクリーンショットで発見。Title 欄に2文(ビート1＋ビート2)をまとめて貼ると、
   カードには1文目だけが太字見出しとして表示され、2文目が識別部分と地の文でそのまま連結された状態で
   見出しの下に紛れ込み、"Stick.The Zen Koan..." のように**文の切れ目にスペースすら入らない壊れた表示**に
   なることが判明。洞察型で既に採用していた「Title＝短い1文、Subtitle＝場面の要約＋識別部分」という
   構成を、場面描写型にも適用する。すなわち `subtitle` は「ビート2＋識別部分」とし（例: santon
   `"The Teacher Said He'd Earned Sixty Blows With a Stick. The Zen Koan \"Tozan Santon\" (洞山三頓)."`）、
   引き続き140字以内に収める。既存の場面描写型7本(seikousui/hakuju/yaousu/daihisenjugen/reiuntoka/
   heichuga/santon)は[MEDIUM TITLE]/[MEDIUM SUBTITLE]の分割を修正済み(2026-09-16)。

   **Medium 投稿時の Title/Subtitle 分割ミスを防ぐため、EN ファイルにも note と同様の投稿手順コメントを
   付ける**（オーナーの投稿画面で `title` フィールドの全文(識別部分込み)がそのまま Title 欄に貼られてしまう
   事故が発生・2026-08-27）。front matter の直後に以下の形式で、Medium にそのまま貼る文字列を
   あらかじめ分割して明記する:
   ```html
   <!--
   Medium投稿手順:
   1. Medium の Title 欄には、下の [MEDIUM TITLE] の一行だけを貼る(識別部分・末尾のピリオドは含めない)
   2. Medium の Subtitle 欄には、下の [MEDIUM SUBTITLE] の一行をそのまま貼る(140字制限に収まる長さで作成済み)
   3. front matter の title/subtitle フィールドは記事管理・検索用のフル文字列で、Mediumにそのまま貼るものではない

   [MEDIUM TITLE] (識別部分を除いたフック文)
   [MEDIUM SUBTITLE] (subtitle フィールドの値をそのまま)
   -->
   ```
   新規記事は執筆時からこの形式で作成する。既存記事は次に触るタイミングで追記していけばよい
   （遡って一括修正は不要）。

   **タイトルの長さに上限を設ける**（2026-08-17〜、2026-08-27に基準を再引き締め）。mukanjo→bashoan→suikogyu の3記事で、
   フック文に問答のやり取りを丸ごと詰め込む書き方が定着し、タイトルが記事ごとに単調増加していた
   （JA: 96字→116字→127字、EN: 26語→36語→42語。オーナー指摘・2026-08-17）。
   これはフック文に「一問一答」ではなく「二往復・三往復の問答」を丸ごと収めようとしたことが原因。
   一度 JA 70〜90字・EN 24〜32語という目安を設けたが、tokusantakuhatsu(EN 30語)でオーナーから再度
   「タイトルが長い。内容をただ説明している」と指摘された（2026-08-27）。**全記事のタイトル語数を
   実測して並べたところ、7〜21語のタイトルは軒並み「セットアップ→ひとひねり」の2ビートで歯切れよく
   読めるのに対し、24語を超えると (a) 出来事を3つ以上詰め込む、(b) 末尾を `— Which [誰か] called it X`
   のような従属節で締めて記事の結論・解釈をタイトル自身が説明してしまう、のどちらかが起きて
   冗長になる**、という傾向が判明した（tokusantakuhatsu 30語・muinoshinnin 34語・bashoan「婆子焼庵」36語・
   suikogyu 42語が実例）。
   - **目安を EN 18〜24語・JA 55〜75字に引き締める**（旧 24-32語/70-90字は「内容を全部説明できてしまう」
     余地を残しすぎていた）。
   - **ビートは最大2つ**（具体的な行動・場面 → 逆説やひとひねり）。3つ目のビートを足したくなったら、
     それは本文の冒頭段落に回す。
   - **タイトルは「事実・具体的な行動・逆説」で終わらせ、「それが何を意味するか／誰にどう評されたか」の
     説明はタイトルに書かない。** 意味づけをタイトル自身が語ると、記事を読む前に結論を渡してしまいフックが
     死ぬ（tokusantakuhatsu の初稿 `— Which Someone Called the Real Failure` が典型例。「誰か」という
     曖昧な主語で外部の評価を先出ししていた。`— and That Still Wasn't Enough` のような、事実だけで
     終わる逆説に書き換えて解消）。
   フック文は問答の**核心の一往復**（最も強い一言）だけに絞り、背景の問い・経緯は本文の冒頭で語る。

   **タイトルは「具体的な場面描写型」と「抽象的な洞察型」の二択がある**（tokusantakuhatsu でオーナー確認・2026-08-27）。
   場面描写型（例: "A Monk Sat in a Tree. A Governor Called It Dangerous. The Monk Disagreed."）は
   上記の目安（EN 18〜24語・JA 55〜75字）に従う。**洞察型**（記事の核心の主張を場面を出さずに直接言い切る型。
   例: katsu "Shouting Louder Doesn't Wake Anyone."＝JA 30字）は、場面描写がない分もっと短くてよく、
   EN 6〜14語・JA 30〜55字が目安。ただし洞察型は `"[X] isn't/doesn't [Y]"` という否定形の書き出しに
   寄りがちで、この型はすでに5本（anjin「Isn't at Peace」・kissako系「Isn't a Compliment」・
   ukiseikou「Aren't the Treasure」・kanto「Isn't a Pep Talk」・nittensuishu「Isn't Enlightenment」・
   katsu「Doesn't Wake Anyone」）使われている。洞察型を選ぶ場合は、この否定形以外の構文
   （例: tokusantakuhatsu "Not Arguing Back Is the Easy Half."＝肯定の名詞文）を優先する。

   **暫定運用（2026-08-27〜、オーナー指示）**: しばらく**抽象的な洞察型をデフォルト**として新規記事の
   タイトルに採用し、10記事たまった時点でオーナーが振り返り分析を行う。新規セッションは、次のリストに
   スラッグと日付を追記していくこと（1記事目=tokusantakuhatsu）。**リストが10件に達したら、その回の
   作業報告の冒頭で「抽象的な洞察型タイトルが10記事に達しました。振り返りのタイミングです」と
   オーナーに明示的にリマインドすること**（記事を書くたび逐一確認は不要。10件到達時のみでよい）。
   リマインド後は、オーナーの指示があるまでこのデフォルト運用を維持してよい。

   **洞察型タイトル使用実績**:
   1. tokusantakuhatsu（2026-08-27）
   2. kyukyoryutan（2026-08-27）
   3. tairokinpu（2026-08-27）
   4. tarikihongan（2026-09-03、仏教語シリーズ）
   5. senpatsu（2026-09-04）
   6. chudo（2026-09-04、仏教語シリーズ）
   7. kasui（2026-09-05）
   8. kohin（2026-09-05）
   9. aisatsu（2026-09-05）
   10. kufu（2026-09-05）→ **10記事到達。振り返り実施済み(2026-09-05)。**

   > **オーナー決定（2026-09-05）**: 洞察型が10記事に到達したのを機に、場面描写型のタイトル案を
   > 提示したところ、**今後の新規記事10本は場面描写型で作成し、その後あらためて検討する**方針となった。
   > 次の新規記事（この決定より後に作成する最初の1本）から、洞察型ではなく場面描写型（EN 18〜24語 /
   > JA 55〜75字、2ビートまで、事実・逆説で終える。上記「場面描写型」節の基準に従う）をデフォルトにする。
   > 下記に使用実績を記録し、10本に達したら同様に振り返りを提案すること。

   **場面描写型タイトル使用実績（2026-09-05〜）**:
   1. seikousui（2026-09-07）
   2. hakuju（2026-09-07）
   3. yaousu（2026-09-09）
   4. daihisenjugen（2026-09-10）
   5. reiuntoka（2026-09-12）
   6. heichuga（2026-09-13）
   7. santon（2026-09-15）
   8. ginwan（2026-09-17）
   9. jofukyo（2026-09-17、仏教語シリーズ）
   10. mosshoseki（2026-09-19）→ **10本目到達。振り返り実施済み(2026-09-23)。**

   > **オーナー決定（2026-09-23）**: 場面描写型が10記事に到達したのを機に振り返りを提案したところ、
   > **場面描写型を継続する**方針となった（Medium Story previewカードでの見え方が安定していることも
   > 理由の一つ）。次の10本も引き続き場面描写型（EN 18〜24語 / JA 55〜75字、2ビートまで、事実・逆説で
   > 終える。Medium Title欄には最初のビートのみを渡し、2つ目のビート+識別部分はSubtitle欄に回す
   > =2026-09-16のルール変更を踏襲）をデフォルトにする。下記に11本目以降を追記し、10本に達したら
   > 同様に振り返りを提案すること。

   **場面描写型タイトル使用実績・第2クール（2026-09-23〜）**:
   1. seiten（2026-09-25）
   2. tanka（2026-09-30）
   3. shakkyo（2026-10-01）
   4. saisho（2026-10-01）
   5. gensha（2026-10-01）
   6. sokushin（2026-10-02、仏教語シリーズ）
   7. kenren（2026-10-07）
   8. yuzan（2026-10-08）
   9. suigan（2026-10-24）
   10. gedo（2026-10-30）
   11. shosei（2026-11-18）
   12. sottaku（2026-11-18）
   13. daizui（2026-11-28）
   14. zakyu（2026-11-28）
   15. shimon（2026-12-02）
   16. shumi（2026-12-02）
   17. dokuza（2026-12-05）
   18. toshu（2026-12-09）
   19. renge（2026-12-10）
   20. indaramo（2026-12-10、仏教語シリーズ）
   21. kosetsu（2026-12-17）
   22. gyuka（2026-12-18）
   23. kanba（2026-12-18）
   24. saigyu（2026-12-18）
   25. hanzu（2026-12-22）
   26. tenpei（2026-12-23）
   27. kejo（2026-12-23、仏教語シリーズ）
   28. seijo（2026-12-24）
   29. nigabyakudo（2026-12-24、仏教語シリーズ）

   > 10本に達したら同様に振り返りを提案すること。

   執筆後にタイトルの字数・語数をコードで確認する:
   ```bash
   # JA タイトル文字数
   python3 -c "import re;t=open('article-ja.md').read();m=re.search(r'^title: \"(.+)\"',t,re.M);print(len(re.sub(r'\s','',m.group(1))))"
   # EN タイトル語数
   python3 -c "import re;t=open('article-en.md').read();m=re.search(r'^title: \"(.+)\"',t,re.M);print(len(re.findall(r\"[A-Za-z']+\",m.group(1))))"
   ```

   **検索流入を意識したタイトル・見出し設計**（オーナー指示・2026-08-17〜、新規記事から適用。
   既存の公開済み記事は遡って直さない）。専任の SEO エージェントは置かない
   （Medium はタグ・Publication 経由の内部流入が主で、キーワード調査ツールも無いため）。
   代わりに、事実確認の WebSearch ついでに以下を確認し、タイトル・見出しに反映する軽量な運用とする。
   - ネタ調査の WebSearch 時に、その禅語・公案が英語圏で何と呼ばれているか（例:
     "Nanquan Kills the Cat", "the water buffalo koan" 等）も併せて見ておく。
     EN タイトルの識別部分（`The Zen Case "X" (漢字).`）は、その定訳・通称に寄せる
     （造語的な言い換えを避ける）。
   - JA タイトルの正式名・読みは、既存の複数サイトで実際に使われている表記・ふりがなと一致させる
     （mukanjo の「むかんしょ」→「むかんじょ」訂正のように、自己流の読みを避ける）。
   - 見出し（`## `）は本文の要旨を検索可能な語で表す（比喩だけに寄りすぎない）。
     見出しの使い回し回避ルール（既出）と両立させる。
   - タグ設計（`tag-strategist`）は既存どおり Medium 内の発見性（タグ・Publication）を担当。
     本項目はそれに加えて、Google 等の外部検索からの流入も見込んだタイトル表記の一致を狙うもの。
2. **カバー生成** — `python3 tools/build_covers.py <slug>`（JOBS に slug 追加）。**正式名を優先**（崩れれば字サイズ/字間で調整）。
3. **タグ付け** — Medium 5 タグ（1 つ目最重要・固定ペア Self Improvement / Mindfulness・広リーチ＋ニッチ）を設計し、
   `articles/tag-tracker.md` と各記事 front matter に記録。note 版は日本語ハッシュタグを front matter に。
4. **インデックス更新** — `articles/note/README.md` / `articles/covers/README.md` / `tag-tracker.md`。
5. **ファクトチェック（自動・オーナー指示・2026-08-17〜）** — commit の前に、`fact-checker` エージェント
   （`.claude/agents/fact-checker.md`、model: opus）を**必ず呼び出す**。EN/JA 記事本文と front matter の
   `source:` を渡し、出典の前後関係・引用の逐語性・断定過多・定型文衝突を再検証させる。
   これは毎回自動実行するステップであり、「Opus で精査して」という指示を都度待たない。
   指摘が返ってきたら、**このエージェント自身はファイルを編集しないため、指摘の適用は呼び出し元(自分)が行う**。
   全指摘に対応し終えてから commit する。指摘ゼロでも、実行したこと自体を進捗として一言報告する。
5b. **JA 単独通読（自動・2026-09-26〜）** — fact-checker 反映と推敲パスのあと、`ja-reader` エージェント
   （`.claude/agents/ja-reader.md`、model: opus）に **JA ファイルのパスだけを渡す（EN は渡さない）**。
   指摘は比喩を使わず平叙文で直し、直した箇所だけもう一度 `ja-reader` に読ませる。
   JA の `source:` には「音読確認を実施」と書かず、`ja-reader 通読済み(YYYY-MM-DD、指摘N件→全件平叙化)` と
   実際の確認結果を書く。詳細は [`ja-naturalness-prevention.md`](ja-naturalness-prevention.md)。
6. **commit & push**（作業ブランチ）。

**一時停止して確認する判断点（ここだけは自動化しない）**:
- 長い禅語でカバーの字組みが崩れる場合（都度判断）。
- 事実関係が不確かで断定できない場合（捏造しない・要確認として相談）。
- 既存記事とテーマ/切り口が重複する疑いがある場合。
- `status`（公開状況）・`published_url` はオーナー確認事項として空のまま残す。

## ボリューム目安（実証済み）

| 版 | 目安 | 備考 |
|---|---|---|
| 日本語 | **~1,900〜2,100 字**（実質） | 基準サンプル `note_02_阿吽.md` = 2,276 字 |
| 英語（Medium） | **~720〜750 words** | CLAUDE.md の 700〜1,500 words の範囲内で、厚めのサンプルに合わせる |

> ⚠️ **この目安は下限を守るためのものであり、上限に収めるための目安ではない**（オーナー指示・2026-08-09）。
> 事実確認・誠実な断り・重複回避などに必要な記述を、目安に収めるために削ってはいけない。
> 上振れ（CLAUDE.md の上限 EN 1,500 words 以内で）は許容する。**足りない（目安を下回る）ことのほうが問題**。
> 執筆時に語数/字数が目安を超えていても、内容を削ってレンジに合わせ込む作業はしないこと。

- 語数・字数は**コードで計測**する（暗算しない）:
  ```bash
  # 英語（語数）
  python3 -c "import sys,re;t=open(sys.argv[1]).read();print('words:',len(re.findall(r\"[A-Za-z']+\",t)))" article.md
  # 日本語（おおよその文字数・空白/改行除く）
  python3 -c "import sys,re;t=open(sys.argv[1]).read();print('chars:',len(re.sub(r'\s','',t)))" article.md
  ```

## JA の敬体/常体チェックは目視だけでなくコードでも行う（2026-08-17〜）

bashoan の初回執筆で、目視レビューだけでは常体（だ・である調）の文末が3箇所（「心が波立つこともない。」
「食事を運んでくる。」「季節がめぐる。」）見落とされ、後日のオーナー改訂レビュー時に発見された。
語数/字数と同様、**register の一貫性も執筆直後にコードでチェックする**。

```bash
python3 -c "
import re
t = open('article.md').read()
body = t.split('-->')[1]  # note投稿手順コメントの後ろ
lines = [l for l in body.split(chr(10)) if l.strip() and not l.startswith(('#','*','＊','──','【','-'))]
polite = ['です','ます','でした','ません','でしょう','ください','なさい','んです','のです','のでしょう','ました','ましょう','ますか','でしたか','ですか']
for l in lines:
    for s in re.split(r'(?<=。)', l):
        s = s.strip()
        if not s or not s.endswith('。'): continue
        core = s[:-1]
        if any(core.endswith(p) for p in polite): continue
        if core.endswith('か') or '」' in s[-3:] or '』' in s[-3:] or core.endswith(('＊1','＊2','＊3')): continue
        print(repr(s))
"
```
出力される行は、(a) 引用符内の登場人物の発話（例:「〜のようだ。）、(b) 脚注番号での体言止め導入（例: 「〜X＊1。」）、
(c) 「〜か。」型の疑問文の断片 は既存の許容パターンなので除外してよい。それ以外はすべて常体の混在＝要修正。

## 構成の型（実証済み）

サンプルに倣い、以下の流れで書く。

1. **フック** — 具体物・意外性で引き込む
2. **由来の深掘り** — 語の出自・背景
3. **史実性への誠実な言及** — 事実と推測を区別する（下記「史実性の扱い」）
4. **文化的具体物** — 情景を1つ（例: 茶室の一輪挿し／達磨の掛け軸／金閣寺・鏡湖池）
5. **仕事への応用** — 読者の実務に接続
6. **自分の内側への応用** — 内面・習慣への接続
7. **詩的な締め** — 余韻を残す
8. **出典リスト** — 参照元を簡潔に列挙

## 史実性の扱い（重要）

禅語には**厳密には禅宗発祥でない語・出典が確実でない語**がある。断定せず、事実と解釈を分ける。

| 語 | 注意点 |
|---|---|
| 拈華微笑（ねんげみしょう） | 出典は偽経とされる |
| 達磨の言葉 | 解釈が 2 通りある |
| 鏡花水月 | 禅語ではなく**詩論由来**。鏡湖池との直接的な語源関係は確信度が低い |
| 一華開五葉 | 密教／詩論由来の語も含まれ、厳密には禅宗発祥でないものがある |

- 確信度の低い接続には「ここは私の解釈です」に相当する断りを本文に**地の文で**溶かし込む。
- カバー上の「禅語」ラベルは雨シリーズと同じ運用に合わせているが、上記の通り厳密には
  禅語でない語もある点は本文で明記する。

## カバー画像仕様

| 項目 | 値 |
|---|---|
| カバー | 1280 × 720 |
| サムネイル | 600 × 600 |
| 背景 | `#F7F5F0` |
| 墨色 | `#2B2B28` |
| アクセント | `#2C3E50` |
| 構図 | 縦書き大見出し＋右上に「禅語」小ラベル |
| 筆致 | 輪郭ジッター・太細のプレッシャーテーパー・かすれ・にじみ。上→下で掠れが強まるグラデーション |
| フォント | `NotoSerifCJK-Black`（**要・本番標準フォント確認**） |

- ブランドカラーは雨シリーズと共通。
- **カバーも正式名を優先する**（例:「一華開五葉」はカバーも 5 字のまま）。
  字数が多く縦組みのバランスが気になる場合でも**表記は削らず**、字サイズを一段下げる／字間を詰める／
  2 列に割る（例「一華開 ／ 五葉」）で調整する。**意味を担う字（例「開」＝花が"開く"）を落とさない。**
  （旧ルールでは「一華五葉」の 4 字に短縮していたが、意味の欠落・タイトル/検索との不一致を避けるため正式名優先に改訂。
  縦 1 列 5 字でも 1280×720 に収まることを確認済み。）
- カバー生成スクリプトはリポジトリ内 [`../tools/build_covers.py`](../tools/build_covers.py)。
  `python3 tools/build_covers.py <slug>` で再生成（無指定で全件、`COVER_OUT_DIR` で出力先上書き）。
  依存: numpy / scipy / Pillow、フォント: `NotoSerifCJK-Black.ttc`。字数に応じ字サイズを自動調整するため、
  ⚠️ **コンテナが作り直されると依存が消える**(2026-09-25・2026-10-24の2回発生)。復旧手順: `python3 -m pip install numpy Pillow scipy`(`pip` 単体はシステムの別バージョンのPythonを指すことがあるので必ず `python3 -m pip`)。`ImportError: cannot import name '_imaging'` が出たら、システム側のPillowが別バージョン用なので `python3 -m pip install --ignore-installed Pillow`。フォントは `apt-get install -y fonts-noto-cjk-extra`。
  **縦 1 列のまま任意字数に対応**（長い禅語もカバーは正式名のまま。都度、崩れれば字サイズ/字間で調整）。
- **シリーズごとのデザイン差別化（サムネイルだけで見分けられることが必須）**: 禅語シリーズは `JOBS`
  リスト・ラベル「禅語」・背景 `#F7F5F0`・アクセント `#2C3E50`（ネイビー）・モチーフ無し（プレーン）で固定。
  禅語シリーズ以外の新シリーズは、`JOBS_BUDDHIST` のようなシリーズ専用リストを追加し、
  `make_cover(..., accent_color=..., bg_color=..., motif=...)` で背景色・アクセントカラー・背景モチーフの
  **3点を必ず変える**（色だけの差はサムネイル(中央正方形クロップ)では弱く、判別しにくいため）。
  仏教語シリーズは `BUDDHIST_BG_COLOR`（生成り色）・`BUDDHIST_ACCENT_COLOR`（琥珀色）・
  `motif="dharma_wheel"`（法輪の背景モチーフ、`draw_dharma_wheel()`）・ラベル「仏教語」。
  新モチーフを追加する際は、既存シリーズが使っているシルエットと重複させないこと
  （例: 円相は禅画由来のため仏教語シリーズでは避け、法輪＝広く仏教全体の象徴を採用した）。
- note のカバー推奨比率は 1280×670。note 用に流用する場合はリサイズが要る（**要確認**）。

## 要確認・未検証

- ハッシュタグの運用: note のみに付けるか、Medium 側にも付けるか（Medium はタグ機能が本体・[`tag-tracker`](../articles/tag-tracker.md) で管理）。
- 参考文献に URL を併記するか（現状は「大谷大学」「コトバンク」等の簡潔な列挙）。
- カバーの本番標準フォント（`NotoSerifCJK-Black` で確定・`tools/build_covers.py` に反映済み）。
