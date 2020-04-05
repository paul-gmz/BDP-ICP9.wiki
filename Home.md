# ICP 9 (Apache SparkII)
## Introduction
In this ICP, we implement two algorithms, merge sort & depth first search in Apache Spark utilizing Scala programming language. Merge sort is a "divide and conquer" sorting algorithm. It keeps dividing the list into halves until there are only one element left and then merge with the list beside it in a sorted manner. Depth first search graph traversal is a way to know if there is any path between two nodes.
### Input
Merge Sort
* I have 3 functions in my program : main, mergeSort, merge
* main sets all the properties and calls mergeSort function with a list that will be sorted.
* MergeSort function receives 1 list and returns a list. I used pattern matching here. If the list is Nil it returns the list. If the list has only 1 element, it also returns the list. Other cases, it splits the list into half creating a tuple of two lists l1 & l2. It recursively keep splitting the lists until there is only one element left. 
* Merge function takes two lists l1 & l2 and returns a list. I again used pattern matching here. If l1 is Nil, then its just l2 as merging with empty l1 will produce just l2 and vice versa. Other cases, I take first element of l1 and l2 and compare with each other. If h1 (first element of l1) is greater than h2(first element of l2) then I create a new list having h1 as the 1st element and doing the same thing recursively with rest of l1(t1) and l2 and vice versa. Thus it produces a new sorted list. 
![](https://github.com/paul-gmz/BDP-ICP9/blob/master/Documentation/6.PNG)

### Output
Merge Sort
* Output displays a sorted list.
![](https://github.com/paul-gmz/BDP-ICP9/blob/master/Documentation/5.PNG)
## Limitation/Issues
## References
* https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13
* https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala
* https://dzone.com/articles/how-could-scala-do-merge-sort