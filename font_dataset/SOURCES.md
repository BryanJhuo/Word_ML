# HW9 InkTrace 字稿來源

`工整` 是硬筆，`潦草` 是毛筆。新增的字稿採用 InkTrace 的逐筆 SVG 輸出。
`@` 以 InkTrace 提示和下列毛筆字型為參考，逐筆重繪。其餘新增資料以
程式依筆畫參考繪製，毛筆以辰宇落雁體字形的比例、粗細和收筆為參考。
辰宇落雁體缺字按 InkTrace 題字補繪。這些字稿未經 FontDiffuser 生成。

- [InkTrace Web](https://github.com/lctung/InkTrace-Web/tree/bfe1bfa97b89516fc3a1913aa81e3422ba75ce4b) 提供題序、檔名規則和 SVG 輸出器。
- [辰宇落雁體細體 2.0](https://github.com/Chenyu-otf/chenyuluoyan_thin/tree/6e36815b0bec9f4f948298698d00b27a5f0b65c1) 為 Wang, Li-Yu 與 Liu, Wei-Chen 創作，依 [SIL OFL 1.1](licenses/chenyuluoyan-OFL.txt) 授權。用於參考字形及測量字形比例與筆畫粗細。
- [AnimCJK](https://github.com/parsimonhi/animCJK/tree/5bcfadee2ecdea8f87bea22fef6985017b116191) 與 [Make Me a Hanzi](https://github.com/skishore/makemeahanzi/tree/bddc96d41bef78427ed0e034e9f7e31d71fd1b92) 提供漢字、假名和注音的筆畫中線。由這些資料改繪的字稿依 [Arphic Public License](licenses/ARPHICPL.TXT) 散布。SVG 註解記錄重繪來源與日期。
- [Hershey vector font data](https://github.com/kamalmostafa/hershey-fonts/tree/1356bf2f83d380fcef68c887e88675eb9d445d86) 提供拉丁及希臘字母的筆畫參考。Hershey Fonts 由 Dr. A. V. Hershey 在 US National Bureau of Standards 開發，資料格式由 James Hurt 設計。授權與完整署名見 [hershey-fonts.notes](licenses/hershey-fonts.notes)。

## dev 重繪版

硬筆保留題字筆順與字格，在筆畫中加入細微的轉向偏移。
毛筆依同一套題字筆畫另行繪製，以偏斜、弧度和收筆呈現潦草感，行筆中段加入細微手抖。
兩種筆法均採用 InkTrace 書寫框的固定粗細 12，筆壓設為 0。
本版毛筆未使用辰宇落雁體的毛筆字形或測量結果。
毛筆每字至少一筆跨越中央 300 × 300 書寫框，外框仍為 InkTrace 的 900 × 900。
以上原稿來源與授權資訊適用於對應參考筆畫，原版本的字型參考留作來源記錄。
