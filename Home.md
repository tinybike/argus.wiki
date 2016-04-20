**20.4.2016**

dd5c193 - widersyphon, higher recall

```
Syphon Rate: Out of 303 questions we understand 277 (91.42%)
Out of these 277 questions:
  * We didnt find any articles containing all searchwords in 21 (7.58%) cases
  * We didnt find any sentences containing all keywords in 89 (32.13%) cases
Total Answer Rate: We were willing to answer 277-21-89 = 167 (60.29%) questions
----------
[val] Recall = 0.520
[val] Precision = 0.862
[val] F1 = 0.649
----------
Dataset balance (answered only) - golden YES in 34.73%, we output YES in 36.53%

Syphon Rate: Out of 295 questions we understand 276 (93.56%)
Out of these 276 questions:
  * We didnt find any articles containing all searchwords in 19 (6.88%) cases
  * We didnt find any sentences containing all keywords in 99 (35.87%) cases
Total Answer Rate: We were willing to answer 276-19-99 = 158 (57.25%) questions
----------
[test] Recall = 0.496
[test] Precision = 0.867
[test] F1 = 0.631
----------
Dataset balance (answered only) - golden YES in 41.14%, we output YES in 39.24%
```

**19.4.2016**

113898d - new major dataset version with questions extended with "negative-version pairs".  This is the new baseline for future neural model development.

```
Syphon Rate: Out of 303 questions we understand 164 (54.13%)
Out of these 164 questions:
  * We didnt find any articles containing all searchwords in 25 (15.24%) cases
  * We didnt find any sentences containing all keywords in 59 (35.98%) cases
Total Answer Rate: We were willing to answer 164-25-59 = 80 (48.78%) questions
----------
[val] Recall = 0.421
[val] Precision = 0.863
[val] F1 = 0.566
----------
Dataset balance (answered only) - golden YES in 63.75%, we output YES in 62.50%

Syphon Rate: Out of 295 questions we understand 157 (53.22%)
Out of these 157 questions:
  * We didnt find any articles containing all searchwords in 22 (14.01%) cases
  * We didnt find any sentences containing all keywords in 51 (32.48%) cases
Total Answer Rate: We were willing to answer 157-22-51 = 84 (53.50%) questions
----------
[test] Recall = 0.433
[test] Precision = 0.810
[test] F1 = 0.564
----------
Dataset balance (answered only) - golden YES in 64.29%, we output YES in 61.90%
```

**18.4.2016**

192a1d9 - fresh dataset resplit and dataset fixups (mainly some duplicate questions removed), retrained model

```
Syphon Rate: Out of 248 questions we understand 121 (48.79%)
Out of these 121 questions:
  * We didnt find any articles containing all searchwords in 15 (12.40%) cases
  * We didnt find any sentences containing all keywords in 47 (38.84%) cases
Total Answer Rate: We were willing to answer 121-15-47 = 59 (48.76%) questions
----------
[val] Recall = 0.421
[val] Precision = 0.864
[val] F1 = 0.567
----------
Dataset balance (answered only) - golden YES in 77.97%, we output YES in 84.75%

Syphon Rate: Out of 247 questions we understand 123 (49.80%)
Out of these 123 questions:
  * We didnt find any articles containing all searchwords in 20 (16.26%) cases
  * We didnt find any sentences containing all keywords in 43 (34.96%) cases
Total Answer Rate: We were willing to answer 123-20-43 = 60 (48.78%) questions
----------
[test] Recall = 0.415
[test] Precision = 0.850
[test] F1 = 0.557
----------
Dataset balance (answered only) - golden YES in 78.33%, we output YES in 90.00%
```

**14.4.2016**

        Precision = 0.83
        (we are debugging the regression)

**7.4.2016**

	Out of 1664 questions we understand 858 (51.56%)
	Out of these 858 questions:
	We didnt find any articles containing all searchwords in 128 (14.92%) cases
	We didnt find any sentences containing all keywords in 355 (41.38%) cases
	We were able to answer 858-128-355 = 375 (43.71%) questions
	Recall = 0.378787878788
	Precision = 0.866666666667
	f1 = 0.527169505272
	Turk answered YES in 62.93% of answered
	----------
	We answered YES in 61.47% of answered (750)


**23.3.2016**

	note:not yet connected to argus, results after training:
	train 99% 
	test 88.8%


**10.3.2016**

	Out of 1020 questions we understand 628 (61.57%)
	Out of these 628 questions:
	We didnt find any articles containing all searchwords in 83 (13.22%) cases
	We didnt find any sentences containing all keywords in 181 (28.82%) cases
	We were able to answer 628-83-181 = 364 (57.96%) questions
	Recall = 0.477707006369
	Precision = 0.824175824176
	f1 = 0.604838709677
	Turk answered YES in 63.19% of answered
	----------
	We answered YES in 64.00% of answered (750)

**3.3.2016**

	Out of 1020 questions we understand 628 (61.57%)
	Out of these 628 questions:
	We didnt find any articles containing all searchwords in 83 (13.22%) cases
	We didnt find any sentences containing all keywords in 181 (28.82%) cases
	We were able to answer 628-83-181 = 364 (57.96%) questions
	Recall = 0.464968152866
	Precision = 0.802197802198
	f1 = 0.588709677419
	Turk answered YES in 63.19% of answered
	----------
	We answered YES in 62.80% of answered (750)

**30.1.2016**

	Out of 1200 questions we understand 837 (69.75%)
	Out of these 837 questions:
	We didnt find any articles containing all searchwords in 91 (10.87%) cases
	We didnt find any sentences containing all keywords in 242 (28.91%) cases
	We were able to answer 837-91-242 = 504 (60.22%) questions
	Recall = 0.445639187575
	Precision = 0.740079365079
	f1 = 0.556301267711
	Turk answered YES in 64.48% of answered
	----------
	YES answered in 50.52% of turk answers
	Topics:
	sport 7.13%
	politics 4.21%
	stock market 1.63%
	----------
	We answered YES in 70.39% of answered (1057)


**29.1.2016**

	Out of 2438 questions we understand 1429 (58.61%)
	Out of these 1429 questions:
	We didnt find any articles containing all searchwords in 110 (7.70%) cases
	We didnt find any sentences containing all keywords in 308 (21.55%) cases
	We were able to answer 1429-110-308 = 1011 (70.75%) questions
	Recall = 0.508047585724
	Precision = 0.718100890208
	Turk answered YES in 63.50% of answered
	----------
	YES answered in 46.58% of turk answers
	Topics:
	sport 6.57%
	politics 3.88%
	stock market 1.50%
	----------
	We answered YES in 65.58% of answered (1011)


**23.12.2015**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 30 (24.19%) cases
	We were able to answer 124-21-30 = 73 (58.87%) questions
	Recall = 0.403225806452
	Precision = 0.684931506849
	Turk answered YES in 56.16% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 73.97% of answered (73)


**10.12.2015**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 48 (38.71%) cases
	We were able to answer 124-21-48 = 55 (44.35%) questions
	Recall = 0.338709677419
	Precision = 0.763636363636
	Turk answered YES in 52.73% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 54.55% of answered (55)


**7.12.2015**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 44 (35.48%) cases
	We were able to answer 124-21-44 = 59 (47.58%) questions
	Recall = 0.338709677419
	Precision = 0.71186440678
	Turk answered YES in 54.24% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 55.93% of answered (59)



**3.12.2015**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 48 (38.71%) cases
	We were able to answer 124-21-48 = 55 (44.35%) questions
	Recall = 0.322580645161
	Precision = 0.727272727273
	Turk answered YES in 52.73% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 65.45% of answered (55)

**30.11.2015**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 48 (38.71%) cases
	We were able to answer 124-21-48 = 55 (44.35%) questions
	Recall = 0.314516129032
	Precision = 0.709090909091
	Turk answered YES in 52.73% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 81.82% of answered (55)


**26.11.2015:**

	Out of 158 questions we understand 124 (78.48%)
	Out of these 124 questions:
	We didnt find any articles containing all searchwords in 21 (16.94%) cases
	We didnt find any sentences containing all keywords in 48 (38.71%) cases
	We were able to answer 124-21-48 = 55 (44.35%) questions
	Recall = 0.298387096774
	Precision = 0.672727272727
	Turk answered YES in 52.73% of answered
	----------
	YES answered in 58.39% of turk answers
	Topics:
	sport 53.11%
	politics 31.37%
	stock market 12.11%
	----------
	We answered YES in 85.45% of answered (55)

