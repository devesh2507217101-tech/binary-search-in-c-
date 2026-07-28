# Binary Search in C

A simple C program that implements the **binary search algorithm** to find the index of a given element (key) in a sorted array.

## How It Works

Binary search works by repeatedly dividing the search interval in half:

1. Start with the entire array as the search range (`low = 0`, `high = n - 1`).
2. Compare the target `key` with the middle element (`arr[mid]`).
3. If they match, the element is found — return the index.
4. If `arr[mid] < key`, discard the left half and search the right half (`low = mid + 1`).
5. If `arr[mid] > key`, discard the right half and search the left half (`high = mid - 1`).
6. Repeat until the element is found or the search range becomes empty (`low > high`).

Because it eliminates half the remaining elements at each step, binary search runs in **O(log n)** time, much faster than a linear scan (**O(n)**) for large datasets.

## Requirements

- The input array **must be sorted in ascending order**. Binary search will not work correctly on an unsorted array.
- A C compiler such as `gcc`.

## Compilation

```bash
gcc -o binary_search binary_search.c
```

## Usage

```bash
./binary_search
```

You will be prompted to:

1. Enter the number of elements `n`.
2. Enter `n` integers in **sorted (ascending) order**.
3. Enter the element (`key`) you want to search for.

## Example

```
Enter the number of elements: 6
Enter 6 elements in sorted order:
2 4 6 8 10 12
Enter the element to search: 8
Element found at index 3.
```

If the element is not present in the array:

```
Enter the number of elements: 5
Enter 5 elements in sorted order:
1 3 5 7 9
Enter the element to search: 4
Element not found.
```

## Complexity

| Case       | Time Complexity |
|------------|------------------|
| Best case  | O(1)             |
| Average    | O(log n)         |
| Worst case | O(log n)         |

Space complexity: **O(n)** for storing the input array (the search itself uses O(1) extra space, as it's implemented iteratively).

## Notes

- This implementation uses a **variable-length array (VLA)**: `int arr[n];`. This requires a C99-compliant (or later) compiler.
- The program returns immediately (`return 0;`) as soon as the element is found; otherwise it prints "Element not found." after the loop ends.
