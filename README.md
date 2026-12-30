# Comparing Selection Sort and Insertion Sort Growth Rates

## Objective
This project implements and tests two elementary sorting algorithms, selection sort and insertion sort, then measures how their running times grow as the list gets longer. Each algorithm was tested on repeated numbers, negative numbers, reversed lists, nearly sorted lists, and large random lists, and was checked against Python's built-in sorted() function. Timing the sorts across list sizes from 500 to 4000 shows how the work grows with input size. Understanding these growth rates helps a developer choose the right algorithm before a program has to handle large amounts of data.

## Skills Learned
- Writing unit tests for a sorting algorithm and an isSorted check
- Testing edge cases such as duplicates, negative numbers, reversed order, and nearly sorted lists
- Comparing a custom sort's results with Python's built-in sorted() function
- Choosing a trial count by comparing confidence intervals across groups
- Measuring running time across increasing list sizes and fitting a trendline
- Explaining why selection sort and insertion sort are both O(n²) but run at different speeds

## Tools Used
- Python 3.13.14
- IDLE, used to run the tests and the timing programs and view their output
- Python's built-in sorted() function, used as the reference for checking the insertion sort result
- Claude and ChatGPT, used for planning, organizing code, explaining errors, and tightening my writing, with my own review of every change

## Steps

### Part 1: ArrayUtility isSorted Tests
I wrote two tests for isSorted(), which checks whether a list is already in order. The first test uses a sorted list with repeated and negative numbers, to make sure equal neighbors do not cause a false result. The second test uses a list that is sorted everywhere except the last pair, to make sure the function checks the whole list.

![Ref 1: Source code for testIsSortedTrueWithDuplicatesAndNegatives, which checks that a sorted list with repeats and negative numbers returns true.](images/ref1.png)
*Ref 1: Source code for testIsSortedTrueWithDuplicatesAndNegatives, which checks that a sorted list with repeats and negative numbers returns true.*

![Ref 2: Source code for testIsSortedFalseWhenOnlyLastPairIsWrong, which checks that a list wrong only at the end returns false.](images/ref2.png)
*Ref 2: Source code for testIsSortedFalseWhenOnlyLastPairIsWrong, which checks that a list wrong only at the end returns false.*

![Ref 3: IDLE Shell output for the ArrayUtilityTest file, showing 5 tests run and OK.](images/ref3.png)
*Ref 3: IDLE Shell output for the ArrayUtilityTest file, showing 5 tests run and OK.*

### Part 2: Selection Sort Implementation and Test
I tested selection sort with two lists. The first has 12 numbers with repeats and negative numbers in random order. The second has 15 numbers in fully reversed order, which is the hardest starting order because every number is out of place. Both tests passed.

![Ref 4: IDLE Shell output for the SelectionSortTest file, showing 2 tests run and OK.](images/ref4.png)
*Ref 4: IDLE Shell output for the SelectionSortTest file, showing 2 tests run and OK.*

![Ref 5: Program output for the selection sort algorithm, showing a random array of 10 elements before and after sorting, with the result confirmed as sorted.](images/ref5.png)
*Ref 5: Program output for the selection sort algorithm, showing a random array of 10 elements before and after sorting, with the result confirmed as sorted.*

![Ref 6: Source code for testMixedNumbersWithDuplicatesAndNegatives, which sorts a 12-number array and compares it to the expected result.](images/ref6.png)
*Ref 6: Source code for testMixedNumbersWithDuplicatesAndNegatives, which sorts a 12-number array and compares it to the expected result.*

![Ref 7: Source code for testReverseOrderArray, which sorts a 15-number array that starts fully backward.](images/ref7.png)
*Ref 7: Source code for testReverseOrderArray, which sorts a 15-number array that starts fully backward.*

### Part 3: Selection Sort Trial Analysis
I ran the sort with 11, 21, 31, 41, and 51 trials at a list size of 1000. The mean times were close across all five groups, from 21.10 ms to 25.44 ms. I chose 41 trials because the results became steady by that point, and going to 51 trials did not change them much.

![Ref 8: Timing output for selection sort at list length 1000, showing the minimum, maximum, mean, and confidence interval for 11, 21, 31, 41, and 51 trials.](images/ref8.png)
*Ref 8: Timing output for selection sort at list length 1000, showing the minimum, maximum, mean, and confidence interval for 11, 21, 31, 41, and 51 trials.*

### Part 4: Selection Sort Growth Analysis
I tested list sizes from 500 to 4000 in steps of 500, using 41 trials for each size. The mean time rose from 4.90 ms at size 500 to 800.16 ms at size 4000. When the list size doubled from 1000 to 2000, the mean time went from 19.82 ms to 88.00 ms, about 4.4 times larger. The trendline equation is y = 4E-06x^2.2478 with an R^2 of 0.834. The 4000 result was higher than the pattern predicts, which I attributed to background activity on my computer. My conclusion is that selection sort is O(n²), because it checks every remaining number to find the smallest one, over and over.

![Ref 9: Timing output for selection sort growth, showing the minimum, maximum, mean, and confidence interval for list sizes from 500 to 4000 with 41 trials each.](images/ref9.png)
*Ref 9: Timing output for selection sort growth, showing the minimum, maximum, mean, and confidence interval for list sizes from 500 to 4000 with 41 trials each.*

![Ref 10: Trendline chart of mean time against list size for selection sort, with the equation y = 4E-06x^2.2478 and R^2 of 0.834.](images/ref10.png)
*Ref 10: Trendline chart of mean time against list size for selection sort, with the equation y = 4E-06x^2.2478 and R^2 of 0.834.*

### Part 5: Insertion Sort Implementation and Test
I added insertion sort to the same test and timing setup. I tested it with a list that is sorted except for the last number, 0, which should move to the front. I also tested a random list of 500 numbers, compared the result to Python's sorted() function, and confirmed that the sort changes the same array instead of creating a new one. The insertion sort test file passed all five tests.

![Ref 11: Source code added to main() to run insertion sort through the same test, using the InsertionSort algorithm and the visual test method.](images/ref11.png)
*Ref 11: Source code added to main() to run insertion sort through the same test, using the InsertionSort algorithm and the visual test method.*

![Ref 12: Program output for the insertion sort algorithm, showing a random array of 10 elements before and after sorting, with the result confirmed as sorted.](images/ref12.png)
*Ref 12: Program output for the insertion sort algorithm, showing a random array of 10 elements before and after sorting, with the result confirmed as sorted.*

![Ref 13: Source code for testNearlySortedArray, which sorts a list of 12 numbers where only the last number is out of place.](images/ref13.png)
*Ref 13: Source code for testNearlySortedArray, which sorts a list of 12 numbers where only the last number is out of place.*

![Ref 14: Source code for testLargeRandomArraySortedInPlace, which sorts a 500-number random array, compares it to Python's sorted() result, and confirms the sort happens in place.](images/ref14.png)
*Ref 14: Source code for testLargeRandomArraySortedInPlace, which sorts a 500-number random array, compares it to Python's sorted() result, and confirms the sort happens in place.*

![Ref 15: IDLE Shell output for the InsertionSortTest file, showing 5 tests run and OK.](images/ref15.png)
*Ref 15: IDLE Shell output for the InsertionSortTest file, showing 5 tests run and OK.*

### Part 6: Insertion Sort Analysis
For the trial analysis at list size 1000, the mean times ranged from 46.78 ms to 101.30 ms, and the 11-trial group had the widest spread. I used 41 trials again so both algorithms were tested the same way. For growth, I tested the same list sizes from 500 to 4000 with 41 trials each. The mean time rose from 10.57 ms at size 500 to 676.02 ms at size 4000. The trendline equation is y = 0.0001x^1.8747 with an R^2 of 0.7969. The size 2000 result was higher than expected and the size 2500 result was lower, which I attributed to timing noise. The exponent, 1.8747, is close to 2, so the data supports O(n²) for insertion sort on random lists.

![Ref 16: Timing output for insertion sort at list length 1000, showing the minimum, maximum, mean, and confidence interval for 11, 21, 31, 41, and 51 trials.](images/ref16.png)
*Ref 16: Timing output for insertion sort at list length 1000, showing the minimum, maximum, mean, and confidence interval for 11, 21, 31, 41, and 51 trials.*

![Ref 17: Timing output for insertion sort growth, showing the minimum, maximum, mean, and confidence interval for list sizes from 500 to 4000 with 41 trials each.](images/ref17.png)
*Ref 17: Timing output for insertion sort growth, showing the minimum, maximum, mean, and confidence interval for list sizes from 500 to 4000 with 41 trials each.*

![Ref 18: Trendline chart of mean time against list size for insertion sort, with the equation y = 0.0001x^1.8747 and R^2 of 0.7969.](images/ref18.png)
*Ref 18: Trendline chart of mean time against list size for insertion sort, with the equation y = 0.0001x^1.8747 and R^2 of 0.7969.*

### Part 7: Reflection
Both algorithms are O(n²) for random data, but their measured times differ. Selection sort always has to scan the remaining numbers to find the smallest one, while insertion sort can finish sooner on nearly sorted data. My tests showed that correct results on tricky cases matter as much as timing. The noisy points in both growth charts taught me that a single background interruption can distort a result, so the trend has to be read as a whole. I used AI to plan the work, organize my code, and explain errors, but I wrote and ran all of the code and tests, collected all of the timing results, and chose the trial counts and conclusions myself.
