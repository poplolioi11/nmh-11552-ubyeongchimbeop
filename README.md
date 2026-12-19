# 《우병침법》（牛病鍼法，韓國國立韓文博物館藏 한구 6556） / Ubyeongchimbeop — A Korean Veterinary Scroll on Cattle in Historical Hangul

《우병침법》（檢索用譯題《牛病鍼法》）是韓國國立韓文博物館所藏的諺文獸醫手卷，館號 한구 6556，館方推定為十九世紀末抄本，抄者不詳。卷中記載牛隻病名及照護，首尾重題。圈記、方言詞與舊拼法可用於研究韓國獸醫史、畜牧文化及韓語書寫。

舊諺文連筆密集，保留大量暫讀或未辨字。引用前請對照原圖。全卷 4 幅附原圖連結，提供逐欄及閱讀用 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐幅回圖裁定，附校訂紀錄。未經韓語史專家審定或人工全文校訂。

Ubyeongchimbeop (우병침법) is an anonymous Korean veterinary scroll in Hangul. The National Hangeul Museum dates this manuscript, Hangu 6556, tentatively to the late nineteenth century. Vocabulary for cattle ailments, manuscript circles and historical spellings document rural veterinary writing and regional language use.

Many cursive Hangul readings are tentative or unresolved. Please check the images before quoting. The dataset links all four photographs to their scans. It includes column and reading texts, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the scans, with a decision log. No expert review or full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25427720) · [系列 DOI](https://doi.org/10.5281/zenodo.25427510) · [書誌](https://archives.hangeul.go.kr/ko/M000000605/archv/ot/view?rcrdId=11552) · [館藏資料](https://archives.hangeul.go.kr/ko/M000000605/api/archv/ot/view?rcrdId=11552) · [GitHub](https://github.com/poplolioi11/nmh-11552-ubyeongchimbeop)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

**舊諺文行草多處難辨。請先查逐欄本中的暫讀符號，再按幅號核對原圖。**

- 一件手卷由右至左分四次攝影，首尾都有題名。卷端痕跡及圈記參見原圖。中文題名為檢索用譯題。
- 相鄰影像有重攝。只錄平展部分，每個重複欄在前一幅錄一次。frames.tsv 的 previous_overlap 欄指向與本幅右端重疊的前一幅。
- 舊諺文連筆密集，多處音節與分字尚有疑問。引用前請核對原圖。〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字，｜分隔雙行。閱讀本用括號合讀小字。保留舊諺文，不轉寫為現代韓語，不補現代標點。 共 107 個轉錄單位。例「003R01」是第三幅除去重攝後的第一欄。閱讀版分段僅供定位，請用能顯示古韓文字母的字型閱讀 TXT。

Read the scroll from right to left, starting on 001. Both the opening and closing titles are transcribed. The overlapping columns appear once, in the earlier of each pair of photographs. The Chinese title is a supplied search aid.

- [分區索引](regions.tsv) 以每幅縮覽圖左上為原點，x、y、w、h 為估計像素座標及寬高。按 view_width、view_height 及原圖比例換算。分區可疊合。
- [small-text.tsv](small-text.tsv) 列 3 段小字。start、end 為逐欄 Unicode 碼位，從零起算，含括號，終點不含。
## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 182 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 177 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links the museum record and each source image. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分開保存，逐幅回圖核對，另附校記。直欄從右至左。比對重攝處的欄首、欄尾與筆跡，重複完整欄只收一次。保留圈記與舊拼法，未按現代韓語改寫。</p><p>Two separately recorded AI readings were compared with the images and editorial decisions logged. Columns run from right to left. Overlapping passages were aligned by handwriting at the beginning and end of each column. Historical spelling and circle marks are retained.</p>

## Notes

<p>국립한글박물관 소장, 우병침법(필사본, 19세기 추정), 한구 6556, OT2019-S067-F01-T0050. 공공누리 제1유형(출처표시). 원본을 전사하고 편집함. 同一手卷分四幅拍攝，館錄尺寸 158 × 16 公分。僅供歷史研究，不附館方影像。</p><p>National Hangeul Museum, Hangu 6556. Korea Open Government License Type 1 (attribution). Four photographs cover one handscroll measuring 158 × 16 cm. No scans are redistributed. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《우병침법》（牛病鍼法，韓國國立韓文博物館藏 한구 6556） / Ubyeongchimbeop — A Korean Veterinary Scroll on Cattle in Historical Hangul*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25427720

請透過 [GitHub Issues](https://github.com/poplolioi11/nmh-11552-ubyeongchimbeop/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
