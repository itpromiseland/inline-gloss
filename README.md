# 随读 Inline Gloss

[打开阅读器](https://itpromiseland.github.io/inline-gloss/)

选择 UTF-8 TXT 或无加密 EPUB，点击「载入阅读」。书刊在浏览器本机处理。默认 5,000 词档，支持每千词切换至 50,000、全部注释和纯英文。排名超过选定档位的词和榜外词，有释义时显示中文。可导出静态 HTML，EPUB 输入还可导出带注释的 EPUB。仅打开可信的书籍。

离线阅读请下载整个仓库并解压，将 index.html、frequency.js、gloss0.js 和 gloss1.js 放在一起，用支持 DecompressionStream 的新版浏览器打开 index.html。

## 分级与许可

- frequency.js 基于 Robyn Speer 的 [wordfreq](https://github.com/rspeer/wordfreq) 英语数据 large_en.msgpack.gz，筛选英文拼写，按词频分组还原相对频率，合并部分屈折词形后重新排序，保留前 50,000 项。此为随读估算排名，非 COCA 或官方词汇量测验。改编数据采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，请保留文件内完整署名与许可。感谢 OpenSubtitles 和 Marc Brysbaert 等作者，SUBTLEX 数据可免费获取。网页使用独立编写的查询代码。
- gloss0.js 与 gloss1.js 收录 94,492 条精简释义，选自 [ECDICT](https://github.com/skywind3000/ECDICT)（MIT），含人工修订。前 50,000 项中 43,995 项有直接释义。词形归并和多义词释义可能有误，未匹配词保留原文。
- JSZip 3.10.1 许可见 LICENSE.txt。

## 自定义词表

可用自有的 COCA 格式 UTF-8 TSV（排名、单词、中文释义、可选词形）替换默认分级，使用最高 20,200 档。也可选填 OALD8 格式补充表。更换后重新载入。默认不请求外部词表。
