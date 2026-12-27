# 《北山醫話》前集三卷（正德四年，千葉大學附屬圖書館亥鼻分館，國書 300054994） / Kitayama iwa — Medical Essays in Edo Japan, First Collection (1714)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25429864)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《北山醫話》前集上、中、下三卷以漢文短篇論醫，從病名、飲食與本草談到醫書中的辨疑。千葉大學所藏正德四年（1714）本保留三層目錄、朱筆葉碼和正文旁線，可將同書不同篇目的檢索線索與讀者留痕對照。

全冊 99 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Kitayama iwa brings together short essays in literary Chinese on disease names, food, materia medica and the interpretation of earlier medical books. The three parts of this first collection, printed in 1714, survive here in a Chiba University copy with red folio numbers in three-tier contents lists and red marks beside the text.

All 99 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300054994-kitayama-iwa/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25427942) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054994) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054994/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054994-kitayama-iwa)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3 幅是扉頁及序。三卷的目錄分別起於 009、035、067 左面，正文起於 010、036、068 左面。097 為刊記，098 尚有倒置邊字。
- 每卷目錄分三層，依上、中、下各自從右往左讀。〔朱…〕是朱字記號，與刊本文字分開。朱筆線條和藏章參照 frames.tsv 的幅註與原圖，筆跡年代未定。
- 扉頁題《北山醫話》，本冊只見前集三卷。首尾紀年不同，查版本時請核對 003 和 097。書脊與外緣的透字不複錄。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點及目錄朱筆葉碼，雙行小註合讀，正文疑讀照留。○、●、。及頓點保留原書句讀，點形及辨讀可能有別。均照原書，不另加現代句讀。 共 1870 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

Contents lists start at 009 L, 035 L and 067 L. The three parts open on 010 L, 036 L and 068 L. Read the lists by tiers, right to left. Red marks are described separately. Compare the dates on 003 R and 097 R.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 15912 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 437 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 428 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分開保存，再對照原圖逐欄覆核，附校訂紀錄。目錄逐題分列，訓點保留在逐欄本，朱線另述於幅註。</p><p>Two separate AI readings were checked against the images. A decision log is included. Contents entries are separated. The column text retains reading aids. Frame notes describe red marks.</p>

## Notes

<p>千葉大學藏 74398。第 3 幅扉頁題正德癸巳（1713），第 97 幅刊記正德甲午（1714），依館目以後者為刊年。只收前集三卷。原圖另依館方條件，資料集不含掃描。僅供歷史研究。</p><p>Source DOI 10.20730/300054994, shelfmark 74398. The title leaf bears the date 1713. The catalogue date follows the colophon of 1714. This edition covers the first collection only. Scans are excluded. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《北山醫話》前集三卷（正德四年，千葉大學附屬圖書館亥鼻分館，國書 300054994） / Kitayama iwa — Medical Essays in Edo Japan, First Collection (1714)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054994-kitayama-iwa/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054994-kitayama-iwa/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
