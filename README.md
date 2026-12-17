# 随读 Inline Gloss

[打开阅读器](https://itpromiseland.github.io/inline-gloss/)

选择 UTF-8 TXT 或无加密 EPUB，点击「载入阅读」。默认 5000 词档，排名更靠后的词显示中文释义。可切换全部注释、其他档位或纯英文。文件在浏览器内处理。请使用支持 DecompressionStream 的新版浏览器。下载 index.html 也可离线阅读。

## 词库与来源

默认在载入书刊时直接从 [mahavivo/english-wordlists](https://github.com/mahavivo/english-wordlists/tree/395cebd583d97be61b065d281d16dc49c7e4a8b0) 读取 COCA_20000.txt（20,200 行，重复词取首次排名）、COCA_with_translation.txt 和 OALD8_abridged_edited.txt。优先使用已有 ECDICT 释义，缺失处按词匹配在线释义及人工补词。牛津补充词不参与排序，纯英文模式隐藏全部释义。书刊留在本机，GitHub 接收词表请求。可取消在线加载。主表请求失败时自动回退，牛津表单独失败时保留 COCA 分级。

离线备用库内置 12,031 个词条。中文释义及词形选自 [ECDICT](https://github.com/skywind3000/ECDICT)，按 [TextBlob](https://github.com/sloria/TextBlob/blob/dev/src/textblob/en/en-spelling.txt) 的语料词频合并词形后估算排序，含少量人工补词。许可全文在页面底部。语料偏传统书面英语，分档不等同于 COCA。词义可能不符合语境。

自定义词表格式参考 [mahavivo/english-wordlists](https://github.com/mahavivo/english-wordlists)。不附带原始 COCA 和牛津词表。可选用自己有权使用的 UTF-8 主词表（排名、单词、中文义、可选词形，以制表符分隔）替换默认主词表（此时不请求在线词库），也可单独添加 OALD8 格式补充表。修改后重新载入。

HTML 导出当前档位的静态文本。EPUB 输入还可导出保留原书资源的 EPUB。仅打开可信的书籍。内置 JSZip 3.10.1，见 LICENSE.txt。
