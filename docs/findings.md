# Eldritch Book Stacking Problem

This document outlines the problem formulation, baseline solution, and proposed algorithmic strategy for the Eldritch Book Stacking problem. The goal is to find the tallest possible stack of tomes in order from low to high Elderich Endergy.

## Problem Formulation

The objective of the Eldritch Book Stacking problem is to efficienly stack a series of tomes on a lectern. We are told that the tomes must be stacked in order of low to high Eldritch Energy that is radiating off each tome, while also keeping the tomes in their original left to right order. Our goal is to design an algorithm that identifies the tallest possible stack of tomes while following the constraints of radiating Eldritch Energy and relitive order of the tomes.

## Baseline Solution

To establish a functional baseline, we can implement a naive brute-force strategy. This approach recursively generates all possible subsequences from the sequence of book energies E and checks each one to verify if its energy values strictly increase from left to right. The algorithm then tracks and returns the longest valid stack it finds.

```text
def generateAllsequences(E):
    """
    Generates all possible subsequences of book energies
    while preserving their original order.
    """
    if len(E) == 0:
        return [[]]

    first_element = E[0]
    remaining_elements = E[1:]

    # Generate subsequences from the remaining books
    sub_problem_solutions = generateAllsequences(remaining_elements)

    all_combined = []

    for sub_solution in sub_problem_solutions:
        # Exclude the first element
        all_combined.append(sub_solution)

        # Include the first element
        all_combined.append([first_element] + sub_solution)

    return all_combined


def baselineEldritchBookStacking(E):
    """
    Baseline Algorithm: O(n * 2^n) time complexity.
    Generates all possible subsequences and finds the
    longest one with strictly increasing energy.
    """
    max_height = 0
    best_stack = []

    # Generate all possible subsequences
    all_subsets = generateAllsequences(E)

    for subset in all_subsets:
        is_valid = True

        # Check if the subsequence is strictly increasing
        for i in range(len(subset) - 1):
            if subset[i] >= subset[i + 1]:
                is_valid = False
                break

        # Track the longest valid stack
        if is_valid:
            if len(subset) > max_height:
                max_height = len(subset)
                best_stack = subset

    return max_height, best_stack
```

## Proposed Algorithmic Strategy

To efficiently determine the tallest possible stack of books, we propose using a dynamic programming approach based on the Longest Increasing Subsequence (LIS) problem. The main idea is to build solutions to smaller subproblems by determining the maximum number of books that can form a valid stack ending at each position in the original sequence.

We begin by creating an array, `dp`, where each position is initialized to 1, since every book can form a valid stack by itself. We then iterate through the sequence of books, comparing each book's Eldritch energy with the energies of all preceding books. If a previous book has strictly lower energy, the current book can be added to the stack ending at that previous book. We update the current position in `dp` if this produces a taller stack. After examining all books, the maximum value stored in `dp` represents the height of the tallest possible stable stack. To identify the actual sequence of books, we can also track the previous book in each optimal subsequence and reconstruct the stack.

```text
def eldritchBookStacking(E):
    """
    Proposed Algorithm: O(n^2) time complexity.
    Uses dynamic programming to find the longest
    strictly increasing subsequence of book energies.
    """
    n = len(E)

    if n == 0:
        return 0, []

    # Each book can form a stack of height 1
    dp = [1] * n
    previous = [-1] * n

    # Find the longest valid stack ending at each position
    for i in range(n):
        for j in range(i):
            if E[j] < E[i]:
                if dp[j] + 1 > dp[i]:
                    dp[i] = dp[j] + 1
                    previous[i] = j

    # Find the height and ending position of the tallest stack
    max_height = max(dp)
    max_index = dp.index(max_height)

    # Reconstruct the selected books
    stack = []

    while max_index != -1:
        stack.append(E[max_index])
        max_index = previous[max_index]

    stack.reverse()

    return max_height, stack
```

### Step-by-Step Walkthrough

## Correctness Analysis

Baseline Correctness: The baseline algorithm's rule is to generate every possible subsequence of books while keeping their original order, then check each subsequence to find the longest one where the Eldritch energies are strictly increasing. This baseline is a bad, long form algorithm in terms of running time for this problem but it always works guaranteed because instead of trying to guess which books belong in the final stack, the algorithm considers every possible combination of books without changing their original order. It then eliminates any stack where a book's energy is equal to or greater than the next book's energy. Since every possible and valid arrangement is checked, the algorithm is guaranteed to find the longest possible stack of books with strictly increasing Eldritch energies.

Proposed Algorithm Correctness: The proposed algorithm uses dynamic programming to find the Longest Increasing Subsequence (LIS) of books. It uses a dp array to store the longest valid stack ending at each book and a previous array to track the selected books. By comparing each book to all previous books and only allowing books with strictly increasing Eldritch energy, the algorithm preserves the original order and ensures a valid stack. Since every possible preceding book is considered, the algorithm finds the longest valid stack at each position. The maximum value in dp gives the tallest possible stack, while previous allows us to reconstruct the selected books. This guarantees an optimal solution without checking every possible subsequence.

## Complexity Analysis

Let $n$ be the number of books.

For the brute-force baseline, the algorithm generates and checks all $2^n$ subsets. Checking each subset takes at most $O(n)$ time, so the running time is $\Theta(n2^n)$. Storing all subsets requires $\Theta(n2^n)$ space; generating and checking them one at a time requires $O(n)$ auxiliary space, not counting the result.

For the dynamic-programming approach, the nested loops make $\sum_{i=0}^{n-1} i = n(n-1)/2$ comparisons, so the running time is $\Theta(n^2)$. Initialization, finding the maximum, and reconstructing the stack each take $O(n)$ time and do not change this bound. The `dp` and `previous` arrays, along with the reconstructed stack, require $\Theta(n)$ space.

### Empirical Evaluation

## Results

`benchmark.py` generates an array of random Eldritch energy sizes from 1 through 100 (`L = 100`) for each configured number of books. The benchmark varies the number of books from 5 to 25 (small scale) and from 5 to 1000 (large scale), and runs both algorithms five times on the same generated array at each applicable input book size. Execution time is measured with `perf_counter()` only for the ordering algorithm calls; input generation and CSV writing occur outside the timed section. These measurements represent algorithm runtime rather than the time required to process actual files.

The baseline is restricted to 25 files because its factorial runtime makes larger inputs impractical. Since 25 is the largest benchmark input size, the recorded small scale results contain the same number of runs per size for both the baseline and proposed algorithms. For large scale, the baseline contains only four inputs. The baseline and dynamic programming algorithm are evaluated using the same random Eldritch energy size array.

The tables below reports the arithmetic mean of the recorded runtimes in [`empirical_results_small_scale.csv`](../assets/empirical_results_small_scale.csv) and [`empirical_results_large_scale.csv`](../assets/empirical_results_large_scale.csv). The small scale table is first, and the large scale table is second. A dash (ie, --) indicates that the baseline was not measured at that input book size.

| Number of files (n) | Baseline mean time (seconds) | Dynamic mean time (seconds) |
| ------------------: | ---------------------------: | ------------------------: |
|                   5 |            2.030000105151E-5 |         7.960000220919E-6 |
|                  10 |          0.00064004000087152 |        6.5599990193732E-6 |
|                  15 |            0.034404280000308 |        1.1359999189153E-5 |
|                  25 |                  55.23636196 |         2.126000035787E-5 |

![Small Scale Benchmark Results](../assets/benchmark_results_small_scale.png)

| Number of files (n) | Baseline mean time (seconds) | Dynamic mean time (seconds) |
| ------------------: | ---------------------------: | ------------------------: |
|                   5 |           2.0100000983803E-5 |       0.00018878000046243 |
|                  10 |          0.00038828000033391 |          5.81999993301E-6 |
|                  15 |            0.037086379999528 |        1.2780000542989E-5 |
|                  25 |                  87.21626024 |        2.4000000121305E-5 |
|                  50 |                           -- |       0.00012971999894944 |
|                 100 |                           -- |       0.00037980000124662 |
|                 500 |                           -- |        0.0087750800004869 |
|               1,000 |                           -- |          0.02800425999958 |

![Large Scale Benchmark Results](../assets/benchmark_results_large_scale.png)

The empirical results are broadly consistent with the complexity analysis above. The brute-force baseline has \(\Theta(n2^n)\) running time because it generates and checks every subsequence, while the proposed dynamic-programming algorithm has \(\Theta(n^2)\) running time due to its nested loops. The measurements show the baseline becoming impractical as input book size grows; stopping at an input size of 25 books. The dynamic-programming algorithm was measured through 1,000 books, taking about 0.028 seconds at that size. Small-input timings vary, so they should be interpreted cautiously, but the results demonstrate the practical advantage of the proposed algorithm over the exponential-time baseline for larger inputs.

**The Real-World Impact:** The impracticallity that leads the baseline to only be able to do up to 10 books could potentially occur to an algoritim in the real-world as well. If a certain dataset you need to work with requires larger numbers to get accurate information, an algorithm with a restriced input size can significantly impact your ability to compute with your dataset.

## Test Suite

1. Standard sequence of increasing energies: Tested the input of available books from a random, mixed sequence of energy to the input [2, 5, 3, 8, 6]. The output changes to a maximum height of 3, with the selected books being [2, 5, 8] which simply ensures that the algorithm is selecting the correct books in increasing order of energy of which are available.

2. Input of an empty sequence/no books available: Tested in case the input was changed to an empty sequence [], which makes the output result in a maximum height 0 and the selected books stays as [], verifying that the base case works being 0 books available.

3. Standard sequence of decreasing energies: Tested the input of energies as [9, 7, 5, 3, 1], which makes output change to a maximum height of 1, and it selected the single book with the highest energy being [9] as it can't go to lower energies coming after that.

4. Multiple of the same energies available: Tested the input as [4, 4, 4, 4]. Since the books next to each other must be of strictly increasing energy, the output stays at a maximum height of 1, with the one selected book being any of the available since they are all the same at a value of [4].

5. Negative energies or completely unsorted: Tested the input as [-5, -2, -8, 0, -1] which includes negative values to see how they would be handled. The output results as a maximum height of 3, with the selected books for that height being [-5, -2, 0], meaning it handles negative numbers correctly and still selects the correct books in increasing order of energy with higher negative values (ex. -5) being treated as lower energy than lower negative values (ex. -2).
