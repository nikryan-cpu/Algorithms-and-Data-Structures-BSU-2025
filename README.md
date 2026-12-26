# Algorithms and data structures

C++ solutions from my 2025 algorithms course. Each solution is a standalone program. The links below open the source files directly.

## Selected implementations

| Problem | Approach | Time | Extra space |
| --- | --- | --- | --- |
| [Binary search](1.%20Binary%20Search/0.1%20Binary%20Search/1.%20Binary%20Search/main.cpp) | Find the first matching position and the upper bound | O(log n) per query | O(1) per query |
| [Matrix chain multiplication](2.%20Recurrence%20Relations/0.4%20Matrix%20Multiplication%20Order/Matrix%20Multiplication%20Order/main.cpp) | Try each final split of every interval | O(n³) | O(n²) |
| [Longest common subsequence](2.%20Recurrence%20Relations/0.5%20Longest%20Common%20Subsequence%20%28LCS%29/Longest%20Common%20Subsequence%20%28LCS%29/main.cpp) | Fill a table and trace back matching indices for two sequences of length n | O(n²) | O(n²) |
| [Binary heap check](4.%20Special%20Data%20Structures/0.2%20Is%20Binary%20Heap/0.2%20Is%20Binary%20Heap/main.cpp) | Compare each non-root element with its parent | O(n) | O(1) after loading the array |

## Solution index

### Binary Search

- [Binary Search](1.%20Binary%20Search/0.1%20Binary%20Search/1.%20Binary%20Search/main.cpp)

### Recurrence Relations

- [Frog Path](2.%20Recurrence%20Relations/0.1%20Frog%20Path/Frog%20Path/main.cpp)
- [Units (Part 1)](2.%20Recurrence%20Relations/0.2.%20Units%20%28Part%201%29/1%20%28Part%201%29/main.cpp)
- [Matrix Multiplication Order](2.%20Recurrence%20Relations/0.4%20Matrix%20Multiplication%20Order/Matrix%20Multiplication%20Order/main.cpp)
- [Longest Common Subsequence (LCS)](2.%20Recurrence%20Relations/0.5%20Longest%20Common%20Subsequence%20%28LCS%29/Longest%20Common%20Subsequence%20%28LCS%29/main.cpp)
- [Largest Substring Palindrome](2.%20Recurrence%20Relations/0.6%20Largest%20Substring%20Palindrome/Largest%20Substring%20Palindrome/main.cpp)
- [Strictly Increasing Subsequence Without Gaps](2.%20Recurrence%20Relations/0.7%20Strictly%20Increasing%20Subsequence%20Without%20Gaps/Strictly%20increasing%20subsequence%20without%20gaps/main.cpp)
- [String Conversion](2.%20Recurrence%20Relations/0.8%20String%20Conversion/String%20Conversion/main.cpp)
- [Strictly increasing subsequence almost everywhere](2.%20Recurrence%20Relations/Individual%20Task/Strictly%20increasing%20subsequence%20almost%20everywhere/%D0%A1%D1%82%D1%80%D0%BE%D0%B3%D0%BE%20%D0%B2%D0%BE%D0%B7%D1%80%20%D0%BF%D0%BE%D0%B4%D0%BF%D0%BE%D1%81%D0%BB/main.cpp)

### Search Trees

- [Build a tree](3.%20Search%20Trees/0.1.%20Build%20a%20tree/0.1.%20Build%20a%20tree/main.cpp)
- [Delete From Binary Tree](3.%20Search%20Trees/0.2%20Delete%20From%20Binary%20Tree/Delete%20from%20binary%20tree/main.cpp)
- [Is Binary Tree a Binary Search Tree](3.%20Search%20Trees/0.3%20Is%20Binary%20Tree%20a%20Binary%20Search%20Tree/Is%20Binary%20Tree%20a%20Binary%20Search%20Tree/main.cpp)
- [Problem 36](3.%20Search%20Trees/Individual%20Task/Problem%2036/Problem%2036/main.cpp)

### Special Data Structures

- [Hash Table](4.%20Special%20Data%20Structures/0.10%20Hash%20Table/0.10%20Hash%20Table/main.cpp)
- [Is Binary Heap](4.%20Special%20Data%20Structures/0.2%20Is%20Binary%20Heap/0.2%20Is%20Binary%20Heap/main.cpp)
- [Binomial Heap](4.%20Special%20Data%20Structures/0.3%20Binomial%20Heap/Binomial%20Heap/main.cpp)
- [Huffman Coding](4.%20Special%20Data%20Structures/0.4%20Huffman%20Coding/0.4%20Huffman%20Coding/main.cpp)
- [Road construction](4.%20Special%20Data%20Structures/0.5%20Road%20construction/0.5%20Road%20construction/main.cpp)
- [Road Destruction](4.%20Special%20Data%20Structures/0.6.%20Road%20Destruction/0.6.%20Road%20Destruction/main.cpp)
- [Road Destruction (H)](4.%20Special%20Data%20Structures/0.7%20Road%20Destruction%20%28H%29/0.7%20Road%20Destruction%20%28H%29/main.cpp)
- [The Sum Problem](4.%20Special%20Data%20Structures/0.8.%20The%20Sum%20Problem/0.8.%20The%20Sum%20Problem/main.cpp)
- [217. Contains Duplicate](4.%20Special%20Data%20Structures/217.%20Contains%20Duplicate/217.%20Contains%20Duplicate/main.cpp)
- [48. Archive](4.%20Special%20Data%20Structures/Individual%20Task/48.%20Archive/48.%20Archive/main.cpp)

### Graph Algorithms

- [Canonical view](6.%20Graph%20Algorithms/0.2.%20Canonical%20view/0.2.%20Canonical%20view/main.cpp)
- [Build adjacency list](6.%20Graph%20Algorithms/0.3.%20Build%20adjacency%20list/0.3.%20Build%20adjacency%20list/main.cpp)
- [Canonical view 2](6.%20Graph%20Algorithms/0.4%20Canonical%20view%202/0.4%20Canonical%20view%202/main.cpp)
- [Dijkstra's Algorithm](6.%20Graph%20Algorithms/0.7.%20Dijkstra's%20Algorithm/0.7.%20Dijkstra's%20Algorithm/main.cpp)
- [BFS (Breadth-First Search)](6.%20Graph%20Algorithms/BFS%20%28Breadth-First%20Search%29/BFS%20%28Breadth-First%20Search%29/main.cpp)
- [DFS (Depth-First Search)](6.%20Graph%20Algorithms/DFS%20%28Depth-First%20Search%29/DFS%20%28Depth-First%20Search%29/main.cpp)

## Running a solution

Compile one `main.cpp` at a time. Check the input and output in that file before running it. Some exercises read standard input, while others use files such as `input.txt` and `output.txt` in the working directory.

For example, from the folder containing the binary search source, run

```sh
g++ -std=c++17 -O2 main.cpp -o search
printf '5\n1 2 2 4 8\n2\n2 3\n' | ./search
```
