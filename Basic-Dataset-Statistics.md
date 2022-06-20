# Basic Statistics of the ARC Dataset

### Training
```
base_path:  /home/koepf/code/ARC/data/training
Number of training riddles: 400
Number of training examples: 1301; (w/ test: 1717)
Number of riddles with multiple tests: 14

Train examples per riddle (bincount):
 0:      0 (0.00%)
 1:      0 (0.00%)
 2:     57 (14.25%)
 3:    236 (59.00%)
 4:     78 (19.50%)
 5:     18 (4.50%)
 6:      5 (1.25%)
 7:      3 (0.75%)
 8:      2 (0.50%)
 9:      0 (0.00%)
10:      1 (0.25%)

Input color distribution (bincount):
 0: 110786 (61.97%)
 1:  13121 (7.34%)
 2:   9909 (5.54%)
 3:   9140 (5.11%)
 4:   6740 (3.77%)
 5:   8800 (4.92%)
 6:   3738 (2.09%)
 7:   2344 (1.31%)
 8:  12194 (6.82%)
 9:   2008 (1.12%)

Output color distribution (bincount):
 0:  74840 (54.43%)
 1:  11259 (8.19%)
 2:  10042 (7.30%)
 3:  11237 (8.17%)
 4:   6879 (5.00%)
 5:   6552 (4.77%)
 6:   3485 (2.53%)
 7:   2336 (1.70%)
 8:   9439 (6.87%)
 9:   1419 (1.03%)

Unique colors per input (bincount):
 0:      0 (0.00%)
 1:     11 (0.85%)
 2:    415 (31.90%)
 3:    402 (30.90%)
 4:    207 (15.91%)
 5:    115 (8.84%)
 6:     66 (5.07%)
 7:     33 (2.54%)
 8:     15 (1.15%)
 9:     17 (1.31%)
10:     20 (1.54%)

Unique colors per output (bincount):
 0:      0 (0.00%)
 1:     54 (4.15%)
 2:    361 (27.75%)
 3:    436 (33.51%)
 4:    233 (17.91%)
 5:    127 (9.76%)
 6:     49 (3.77%)
 7:     22 (1.69%)
 8:     10 (0.77%)
 9:      6 (0.46%)
10:      3 (0.23%)

Number of riddles with equal input and output shape: 262
Number of riddles with strictly smaller output shape: 80
Number of riddles with strictly greater output shape: 23
Number of riddles with only single row/column outputs: 12
min input area: 4; max input area: 900;
min output area: 1; max output area: 900;

Top 10 input shapes (distinct shapes: 221):
(10, 10): 200
(3, 3): 157
(9, 9): 62
(5, 5): 43
(12, 12): 33
(15, 15): 32
(7, 7): 31
(11, 11): 30
(13, 13): 28
(6, 6): 27

Top 10 output shapes (distinct shapes: 189):
(3, 3): 190
(10, 10): 180
(9, 9): 60
(4, 4): 56
(6, 6): 49
(5, 5): 41
(15, 15): 35
(1, 1): 32
(7, 7): 30
(12, 12): 29
```

### Evaluation
```
base_path:  /home/koepf/code/ARC/data/evaluation
Number of training riddles: 400
Number of training examples: 1363; (w/ test: 1782)
Number of riddles with multiple tests: 19

Train examples per riddle (bincount):
 0:      0 (0.00%)
 1:      0 (0.00%)
 2:     45 (11.25%)
 3:    217 (54.25%)
 4:     90 (22.50%)
 5:     30 (7.50%)
 6:     14 (3.50%)
 7:      4 (1.00%)

Input color distribution (bincount):
 0: 168607 (58.06%)
 1:  24297 (8.37%)
 2:  15421 (5.31%)
 3:  14631 (5.04%)
 4:  11143 (3.84%)
 5:  14140 (4.87%)
 6:   7905 (2.72%)
 7:   7216 (2.48%)
 8:  21043 (7.25%)
 9:   5989 (2.06%)

Output color distribution (bincount):
 0: 127122 (53.10%)
 1:  22386 (9.35%)
 2:  17451 (7.29%)
 3:  16063 (6.71%)
 4:  11742 (4.90%)
 5:  10763 (4.50%)
 6:   6989 (2.92%)
 7:   6660 (2.78%)
 8:  17228 (7.20%)
 9:   2988 (1.25%)

Unique colors per input (bincount):
 0:      0 (0.00%)
 1:      8 (0.59%)
 2:    333 (24.43%)
 3:    342 (25.09%)
 4:    232 (17.02%)
 5:    163 (11.96%)
 6:    130 (9.54%)
 7:     41 (3.01%)
 8:     36 (2.64%)
 9:     45 (3.30%)
10:     33 (2.42%)

Unique colors per output (bincount):
 0:      0 (0.00%)
 1:     26 (1.91%)
 2:    269 (19.74%)
 3:    370 (27.15%)
 4:    316 (23.18%)
 5:    188 (13.79%)
 6:     90 (6.60%)
 7:     44 (3.23%)
 8:     29 (2.13%)
 9:     20 (1.47%)
10:     11 (0.81%)

Number of riddles with equal input and output shape: 270
Number of riddles with strictly smaller output shape: 69
Number of riddles with strictly greater output shape: 30
Number of riddles with only single row/column outputs: 3
min input area: 4; max input area: 900;
min output area: 1; max output area: 900;

Top 10 input shapes (distinct shapes: 263):
(10, 10): 122
(3, 3): 85
(15, 15): 62
(30, 30): 53
(12, 12): 38
(13, 13): 37
(7, 7): 33
(6, 6): 33
(16, 16): 31
(4, 4): 28

Top 10 output shapes (distinct shapes: 256):
(10, 10): 124
(3, 3): 75
(15, 15): 56
(9, 9): 55
(6, 6): 46
(5, 5): 43
(30, 30): 42
(4, 4): 40
(12, 12): 39
(13, 13): 32
```