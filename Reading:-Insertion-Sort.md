# Insertion Sort
* Insertion sort is one of the three common “simple sorts”. The following are generally referred to as simple sorts:
1. Bubble Sort
2. Selection Sort
3. Insertion Sort
* Insertion is what we call “stable”. A stable sort means that it will keep the original relative order of the input set.
* A stable sort guarantees that the relative ordering for equivalent values be maintained, while an unstable sort makes no such promises.
*  Both bubble and insertion sort are stable, while selection sort is not.
* Insertion sort is really only beneficial on small lists. The threshold for this is approximately 50 items.

## Approach and Algorithm
* At a very high level, an insertion sort has the following algorithm:

1. At each iteration, insertion sort considers one element from input data
2. Identifies it’s proper location among the values that have already been sorted, up until that index
3. Inserts it at it’s location
4. Repeats until it has iterated through the whole list

## Efficiency
* BEST: (Big Omega) At it’s best, the array is already sorted. Giving us an O(n) linear search.

* WORST: (Big O) at it’s worst, the array is reverse sorted, giving us a quadratic runtime of O(n^2)

* AVERAGE: (Big Theta) At average, we can assume a random input of integers inside of our array. This will give us a quadratic approach still. This makes it impractical for large data sets. we are still at an O(n^2)