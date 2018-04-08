准备bib文件目的是完成参考文献数据源的准备，为适应biblatex的参考文献生成，需清楚如下问题:

### 1. 国标的参考文献类型与bib文件中的条目类型是怎么个对应关系？

  GB/T 7714-2015标准中的参考文献类型 |  biblatex中的条目类型
  :----------------------------------:|:---------------------:
  专著 | book
  标准 | standard
  专著中的析出文献 | inbook
  连续出版物 | periodical
  连续出版物的析出文献 | article
  报纸析出的文献 | newspaper
  专利 | patent
  电子资源 | online
  会议录或会议文集 | proceedings
  会议文集中析出的文献 | inproceedings
  汇编或论文集 | collection
  汇编或论文集析出中的文献 | incollection
  学位论文 | thesis
  报告 | report
  手册或档案 | manual
  未出版物 | unpublished

### 2. 参考文献中各个部分的信息如标题等与biblatex中保存这些信息的域是怎么个对应关系？

  GB/T 7714-2015中的文献著录项目 |  biblatex中的域
  :-----------------------------:|:---------------:
  责任者 | author
  题名 | title
  译者 | translator
  版本(主要用于出版物) | edition
  版本(主要用于软件和手册) | version
  出版地 | location/address
  出版者 | publisher
  出版者(大学和研究所) | institution/school
  出版者(会议主办方、手册和电子资源出品方) | organization
  日期 | date
  日期(不可解析的日期) | year
  页码 | pages
  析出文献来源的责任者 | bookauthor
  析出文献来源的标题 | booktitle
  连续出版物题名(期刊名) | journal/journaltitle
  期刊的卷 | volume
  期刊的期/专利号等 | number
  获取和访问路径 | url
  引用日期 | urldate
  数字对象标识符 | doi
  杂项 | note
  文献类型载体标识符 | usera



