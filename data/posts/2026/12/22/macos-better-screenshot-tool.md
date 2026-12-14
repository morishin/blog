---
keywords:
  - 開発
  - macOS
  - スクリーンショット
---

# macOSのスクショをちょっと便利にするツール

普段の仕事では、人に伝えるためにスクリーンショットを撮る場面が多いです。

macOSの標準のスクショは便利ですが、保存されるファイルが重く、撮ったあとに別アプリで注釈を入れる手間もありました。

そこで、無料のオープンソースで、macOS用のスクショツール **PrintScreen** を作りました。標準のショートカットを置き換えて使っています。

https://printscreen.morishin.me/

<video controls muted loop playsinline width="100%" poster="/assets/macos-better-screenshot-tool/ja/demo-poster.webp">
  <source src="/assets/macos-better-screenshot-tool/ja/demo.mp4" type="video/mp4">
  <source src="/assets/macos-better-screenshot-tool/ja/demo.webm" type="video/webm">
</video>

⌘⇧4で範囲を選び、枠・矢印・文字・モザイクを入れて保存するまでの流れです。

---

## 欲しかった機能

普段の作業で困っていたのは、次の3点です。

1. **ファイルサイズを小さくしたい**：SlackやIssueに貼るとき、容量が大きいと扱いにくい。WebP／WebM形式で保存して、容量を大きく減らしたい。
2. **その場で注釈を入れたい**：矢印、テキスト、モザイクを撮影直後に入れられると、別アプリを開く必要がない。
3. **操作が伝わる動画がほしい**：画面収録では、クリック位置や押したキーを表示して、見る人が操作を追えるようにしたい。

---

## 使い方

ショートカットは標準とほぼ同じです。

- `⌘⇧3`：画面全体
- `⌘⇧4`：範囲または窓
- `⌘⇧5`：画面収録

撮影すると編集画面が開き、枠・矢印・テキスト・モザイクを入れて保存できます。保存形式は、初期設定でスクリーンショットがWebP、収録がWebMです。PNG、JPEG、MP4、MOVにも変更できます。

---

## 軽量化の効果

サイトの例では、PNG（約1407KB）をWebP（約119KB）に変換すると約92%小さくなります。画面収録でも、H.264（約2791KB）からWebM（約223KB）で約92%の削減例があります。ただし、結果は内容によって変わります。

---

## 導入時の注意

- 対応OSはmacOS 26以降です。
- WebM形式で保存するには ffmpeg が必要です。`brew install ffmpeg` で入れられます。
- ソースコードはGitHubで公開されており、ライセンスはGPL v3です。

---

## ワークフローの変化

以前は、スクショを撮ってからファイルを小さくし、別アプリで矢印やモザイクを入れていました。今は撮影直後に編集まで終わるので、Slackやissueに貼るまでの手間が減りました。ファイルも軽くなり、貼るときに容量を気にしなくてよくなりました。

---

## おまけ：Finderから変換できるツール

iPhoneで撮ったスクショは、時に数メガバイトもあります。AirDropでMacに届いたものを、そのままSlackやissueに貼るのは少し気が引けます。

そこで、PrintScreenより先に作っていたのが、Finderの右クリックから画像や動画をWebP／WebMに変換できるツールです。撮ったあとの既存ファイルを軽くしたいときに便利です。

https://github.com/morishin/webp-webm-convert-finder-service

![Finderの右クリックメニューにある「Convert to WebP & WebM」](/posts/2026/12/22/macos-better-screenshot-tool/finder-menu.webp)

右クリックのメニューに「Convert to WebP & WebM」が追加されます。

---

## まとめ

毎日使う小道具は、自分で作ると「ここがこうなっていたらいいのに」と思った瞬間に、すぐ形にできます。他人が作ったツールでは、この体験はなかなかできません。AIの発達で、そうした小道具を小さなコストで作れるようになりました。ぜひ、みなさんも自分の日常を少し便利にする小道具を作って、インターネットに自慢してください！
