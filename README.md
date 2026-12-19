# 随读 Inline Gloss

[打开阅读器](https://itpromiseland.github.io/inline-gloss/) · [下载离线版](https://github.com/itpromiseland/inline-gloss/archive/refs/heads/main.zip)

读英文外刊或原版书时，选一个接近自己词汇量的档位，随读就会在较低频的生词后面加上中文释义。支持 EPUB 和 TXT，无需注册或上传词库，书刊只在本机处理。

## 五万词表怎么用？

**先试 5,000 词档。** 排名前 5,000 的词不加注释，排在后面的词以及榜外词，查到释义就会标注。注释太多就调高档位，读起来仍然吃力就调低。每次可调整 1,000 词。

以同一句英文为例，切换档位后会看到不同的注释。

| 词汇量档位 | 阅读效果 |
| --- | --- |
| 3,000 | Tariffs（关税） can fuel inflation（通货膨胀）. |
| 5,000 | Tariffs（关税） can fuel inflation. |
| 10,000 | Tariffs can fuel inflation. |

在当前词表中，inflation 排第 4,710，tariffs 按原形 tariff 排第 6,945。选到 **50,000** 时，有释义的榜外词仍会标注。想隐藏所有注释，选择「纯英文」。

## 五万词表是怎么来的？

随读基于 Robyn Speer 的 [wordfreq](https://github.com/rspeer/wordfreq) 英语词频数据，筛选英文拼写，结合 ECDICT 合并部分词形，累加相对频率后重新排序，取前 50,000 项。例如 decide、decides、decided 和 deciding 共用第 533 位，切换档位时会一起显示或隐藏注释。

词频反映词在语料中出现的频繁程度。这里的排名由随读重新计算，只用来调节阅读时的注释密度，不能据此测出实际词汇量。

| 数据 | 数量 | 用途 |
| --- | ---: | --- |
| 分级词项 | 50,000 | 决定哪些词需要注释 |
| 词形对应关系 | 33,746 | 将部分复数、时态等变化归到原形 |
| 中文释义条目 | 100,497 | 覆盖榜内和榜外词 |
| 榜内直接匹配中文释义的词项 | 50,000 | 100% |

没有匹配到释义的词会保留英文。词形归并可能有误，多义词的简短释义也可能与上下文不符。

## 阅读与导出

选择 UTF-8 TXT 或无加密 EPUB，点击「载入阅读」。可导出当前档位的静态 HTML，EPUB 输入还可导出带注释的 EPUB。仅打开可信的书籍。

离线阅读请下载整个仓库并解压，将 index.html、frequency.js、gloss0.js 和 gloss1.js 放在一起，用支持 DecompressionStream 的新版浏览器打开 index.html。

## AI主题外刊阅读群
<img width="668" height="1054" alt="9910df801c20f6becb56b6faf9be0946" src="https://github.com/user-attachments/assets/8f149a7c-d8b3-4790-80d5-5e1d7ccc3025" />


## 数据来源与许可

- frequency.js 基于 Robyn Speer 的 [wordfreq](https://github.com/rspeer/wordfreq) 英语数据 large_en.msgpack.gz，筛选英文拼写，按词频分组还原相对频率，合并部分屈折词形后重新排序，保留前 50,000 项。此为随读估算排名，非 COCA 或官方词汇量测验。改编数据采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，请保留文件内完整署名与许可。感谢 OpenSubtitles 和 Marc Brysbaert 等作者，SUBTLEX 数据可免费获取。网页使用独立编写的查询代码。
- gloss0.js 与 gloss1.js 收录 100,497 条精简释义，基础释义来自 [ECDICT](https://github.com/skywind3000/ECDICT)（MIT），含人工修订。v1.1.0 通过 AI 辅助补译和词形规则新增 6,005 条释义，另修正 316 条缺少中文的旧记录。分级表全部 50,000 项均可离线查到中文。覆盖率仅统计有中文释义的词项，专名、缩写、多义词及所有格需结合语境判断。榜外未匹配词保留原文。
- JSZip 3.10.1 许可见 LICENSE.txt。

## 自定义词表

可用自有的 COCA 格式 UTF-8 TSV（排名、单词、中文释义、可选词形）替换默认分级，使用最高 20,200 档。也可选填 OALD8 格式补充表。更换后重新载入。默认不请求外部词表。
