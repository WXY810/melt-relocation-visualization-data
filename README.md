# Melt relocation visualization experiments

The dataset contains **14 original LabVIEW measurement files** with 546,326 data rows from October 2025 through February 2026. Each file records elapsed time and 23 temperature channels. The seven numbered runs include the original test notes and a [condition table](condition-table.png).

[Measurement index](measurements.csv) · [Test conditions](conditions.csv) · [Source files](sources.csv) · [SHA-256 checksums](SHA256SUMS.txt)

## Seven numbered runs

Select a run number to open the LVM file or **TXT** to read the accompanying field note. The condition ID comes from the original table. The run number follows the experimental sequence. The last two columns identify the copy in the local 整理 folder and the original note.

| Condition | Run | Date | D (mm) | Pitch (mm) | P/D | Power (W) | 整理 copy | Note |
|---:|---:|:---|---:|---:|---:|---:|:---|:---|
| 1 | [01](run-01_2025-12-24.lvm) | 2025-12-24 | 8 | 11.2 | 1.4 | 500 | 1.lvm | [TXT](run-01_condition.txt) |
| 2 | [02](run-02_2025-12-30.lvm) | 2025-12-30 | 10 | 13.0 | 1.3 | 500 | 2.lvm | [TXT](run-02_condition.txt) |
| 3 | [03](run-03_2026-01-08.lvm) | 2026-01-08 | 10 | 14.0 | 1.4 | 500 | 3.lvm | [TXT](run-03_condition.txt) |
| 4 | [07](run-07_2026-02-05.lvm) | 2026-02-05 | 10 | 15.0 | 1.5 | 500 | 4.lvm | [TXT](run-07_condition.txt) |
| 5 | [04](run-04_2026-01-12.lvm) | 2026-01-12 | 10 | 14.0 | 1.4 | 400 | 3重复数据.lvm | [TXT](run-04_condition.txt) |
| 6 | [06](run-06_2026-01-29.lvm) | 2026-01-29 | 10 | 14.0 | 1.4 | 700 | 5.lvm | [TXT](run-06_condition.txt) |
| 7 | [05](run-05_2026-01-22.lvm) | 2026-01-22 | 12 | 16.8 | 1.4 | 500 | 7.lvm | [TXT](run-05_condition.txt) |

The original table specifies acrylic pellets, paraffin cladding and an aqueous glycerol coolant at a nominal 30 °C. D denotes rod diameter. Power is the total for the rod bundle. [conditions.csv](conditions.csv) also gives the pellet diameter.

**How the records were matched.** Each run was matched to a table column using rod diameter, pitch and power from its own note. The matches describe the written conditions. Several other labels disagree.

- **Run 04, 12 January.** The note specifies 400 W. Identical copies appear in a folder marked 500 W and in 整理 as 3重复数据.lvm.
- **Run 06, 29 January.** The note specifies 700 W. Its copy in 整理 is 5.lvm, while condition 5 in the table specifies 400 W.
- **Run 07, 5 February.** The note gives a 15 mm pitch and 500 W, matching condition 4. Its copy is 4.lvm.

## Other measurements

**Additional records** · [2026-01-16](extra_2026-01-16.lvm), [2026-01-19](extra_2026-01-19.lvm)

Neither record has its own numbered run note. The 16 January file occurs under a 700 W folder, a name identifying a repeat of run 03, and 整理/6.lvm. The 19 January file occurs under a 400 W folder and a name referring to 700 W. Their power settings remain unassigned.

**Preliminary records** · [2025-10-22](pre_2025-10-22.lvm), [2025-10-31](pre_2025-10-31.lvm), [2025-11-10](pre_2025-11-10.lvm), [2025-11-12](pre_2025-11-12.lvm), [2025-12-16](pre_2025-12-16.lvm)

The two October records were recovered from the original preliminary archive. All five records retain their complete headers and data rows.

## Reading the files

- Open an LVM file as tab-separated text using GBK for the Chinese labels. The channel names are on line 23. Numeric records begin on line 24. The final header label, `Comment`, has no corresponding numeric field.
- Use the **second column** (`记录时间`) for elapsed time. The first column is `X_Value`. Columns 3–25 contain temperatures in °C. Read each file's header because the coolant channel is in column 23 for both October records and column 25 for the others.
- The acquisition dates come from the second header. The file-level date reads 2018-05-30 throughout. Each series starts with two zero timestamps. In the 31 October file the time resets to zero at data row 35,808. The original rows are intact.

## Provenance

The 33 LVM source entries include copies from two ZIP archives. Files with identical SHA-256 hashes share one download. All original measurement bytes, seven notes and the condition image are preserved. [sources.csv](sources.csv) maps each copy to the published file. The run 05 directory is shown without a personal annotation.

[videos.csv](videos.csv) lists 55 local MP4 entries and 11 entries inside the two archives. Repeated paths and small files are retained for accounting. The repository contains no video footage.

## 中文索引

点击上表的 **Run** 编号可下载对应的原始测量文件，点击 **TXT** 可查看该次试验的工况记录。**Condition** 是[工况序号表](condition-table.png)中的编号。两套编号按棒径、棒间距和总功率对应。原始标签有冲突时，请结合[来源清单](sources.csv)核查。1 月 16 日和 19 日的附加记录保留原始标签，未指定工况编号。

读取数据时请按 GBK 解码中文表头，用制表符分列。第 23 行为表头，第 24 行起为数据。时间取第 2 列。两份 10 月预实验的冷却剂温度位于第 23 列，其余文件位于第 25 列。10 月 31 日的记录在第 35,808 条数据处时间归零。所有测量值和时间记录均按原样保留。
