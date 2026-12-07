# Лабораторная работа № 5. Сравнение предсказаний структуры белка

## Последовательность

Аминокислоты 1–100 белка TBKBP1 человека (UniProt A7MCY6). [Запись UniProt](https://www.uniprot.org/uniprotkb/A7MCY6) · [Последовательность в формате FASTA](sequence.fasta)

## Предсказание структуры

Для одной цепи запущены два ноутбука ColabFold, адаптированные к локальному выполнению в WSL2 на NVIDIA GeForce RTX 3090. Оба расчёта использовали поиск гомологов MMseqs2 по UniRef и базе последовательностей из проб окружающей среды. Шаблоны отключены.

| Метод | Архитектура и параметры |
| --- | --- |
| RoseTTAFold2 | Веса RF2_apr23, 6 циклов уточнения, seed 0. MSA отфильтровано HHfilter с минимальным покрытием 50% и максимальной идентичностью 90%. |
| AlphaFold2 | Мономерный режим AlphaFold2-pTM, 3 цикла уточнения. Из пяти вариантов выбрана модель с наивысшим средним pLDDT. |

Исходные ноутбуки ColabFold и последующая адаптация распространяются по лицензии MIT. [RoseTTAFold2](https://github.com/sokrypton/ColabFold/blob/main/RoseTTAFold2.ipynb) · [AlphaFold2](https://github.com/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb) · [Лицензия](notebooks/ColabFold-LICENSE.txt)


## Структурное выравнивание

Оба файла PDB загружены в веб-инструмент RCSB PDB Pairwise Structure Alignment. RoseTTAFold2 использована как опорная модель, метод выравнивания — **jFATCAT-flexible**. [Инструмент RCSB PDB](https://www.rcsb.org/alignment) · [Параметры на снимке экрана](alignment/rcsb_input.png) · [Результат в веб-интерфейсе](alignment/rcsb_result.png)

Для загруженных PDB форма RCSB предлагает выбрать цепь и диапазон остатков. Оба файла содержат по одной мономерной модели. В соответствии с указанием `Assembly 1, Chain A` для каждой структуры выбрана вся её единственная цепь A, остатки 1–100.

| Показатель | Значение |
| --- | ---: |
| Совмещённые пары остатков | 68 из 100 (68%) |
| RMSD по Cα | 3,04 Å |
| TM-score | 0,42 |
| Идентичность в структурном выравнивании по данным RCSB | 71% |
| Блоки гибкого выравнивания | 2 |

| Блок | RoseTTAFold2 | AlphaFold2 | Пар |
| --- | --- | --- | ---: |
| 1 | 16, 18–35 | 2, 4–21 | 19 |
| 2 | 36–84 | 36–84 | 49 |

В таблице RCSB идентичность рассчитана по структурному соответствию. Исходные последовательности обеих моделей идентичны. В первом блоке алгоритм совместил участки со сдвигом на 14 позиций. [Полная выдача RCSB](alignment/response.json) · [Журнал запросов](alignment/rcsb_web.log) · [Соответствия и расстояния между Cα](alignment/aligned_residues.csv)

## Наложение в PyMOL

Цепь A модели RoseTTAFold2 окрашена оранжевым, цепь A модели AlphaFold2 — синим. В сессии отображены оба блока по матрицам jFATCAT-flexible. [Сессия PyMOL](visualization/superposition.pse) · [Вид сбоку](visualization/superposition_side.png)

![Наложение моделей RoseTTAFold2 и AlphaFold2](visualization/superposition.png)

## Вывод

Предсказания совпадают частично. Обе модели содержат длинную центральную α-спираль. Для остатков 42–73 среднеквадратичное расстояние между одноимёнными Cα после наложения составляет 1,48 Å. На периферии совпадение хуже. Для остатков 81–84 расстояния между Cα составляют 5,79–8,13 Å, а остатки 85–100 не вошли в выравнивание. У обеих моделей pLDDT на участке 86–100 ниже 50. Средний pLDDT по всей последовательности составляет 63,4 для RoseTTAFold2 и 69,0 для AlphaFold2.

## Файлы

| Материалы | Ссылки |
| --- | --- |
| Выполненные ноутбуки | [RoseTTAFold2](notebooks/RoseTTAFold2.ipynb) · [AlphaFold2](notebooks/AlphaFold2.ipynb) |
| Исходные модели PDB | [RoseTTAFold2](models/RoseTTAFold2.pdb) · [AlphaFold2](models/AlphaFold2.pdb) |
| Экспорт из RCSB | [Наложенные структуры mmCIF](alignment/superposed_structures_mmcif.zip) · [FASTA](alignment/sequence_alignment.fasta) · [Матрицы JSON](alignment/transformation_matrices.json) |
| Наложенные блоки в формате PDB | [RoseTTAFold2](alignment/RoseTTAFold2_superposed.pdb) · [AlphaFold2](alignment/AlphaFold2_superposed.pdb) |
