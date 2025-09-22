# quick_sort
# Quick Sort of Student Marks in C

## 📌 Overview

This program demonstrates **Quick Sort** on dynamically allocated array of **student marks**.  
- It prints the array before sorting, during each swap, and after sorting.  
- Dynamic memory allocation is used for storing marks.  


---

## 📌 Algorithm
Start

Input size_vnk (number of marks).

Allocate memory for marks_vnk[size_vnk].

Generate random marks (0–99).

Print array before sorting.

Call quickSort_vnk(marks_vnk, start_vnk = 0, end_vnk = size_vnk-1, size_vnk).

In quickSort_vnk:

If start_vnk < end_vnk:

Call partition_vnk to find pivot index.

Recursively sort left and right subarrays.

In partition_vnk:

Select pivot = last element.

Place smaller elements left, larger right.

Swap elements using swap_vnk.

Return pivot index.

In swap_vnk:

Swap two elements.

Print current array state.

Print sorted array.

Free memory.

End.
---

## 📌 Pseudocode
```
START

Input size_vnk
Allocate marks_vnk[size_vnk]

FOR i_vnk = 0 to size_vnk-1
marks_vnk[i_vnk] = random number % 100
END FOR

Print marks_vnk (Before Sorting)

CALL quickSort_vnk(marks_vnk, 0, size_vnk-1, size_vnk)

FUNCTION quickSort_vnk(marks_vnk, start_vnk, end_vnk, size_vnk)
IF start_vnk < end_vnk
pivotIdx_vnk = partition_vnk(marks_vnk, start_vnk, end_vnk, size_vnk)
quickSort_vnk(marks_vnk, start_vnk, pivotIdx_vnk-1, size_vnk)
quickSort_vnk(marks_vnk, pivotIdx_vnk+1, end_vnk, size_vnk)
END IF
END FUNCTION

FUNCTION partition_vnk(marks_vnk, start_vnk, end_vnk, size_vnk)
pivot_vnk = marks_vnk[end_vnk]
idx_vnk = start_vnk - 1
FOR j_vnk = start_vnk to end_vnk-1
IF marks_vnk[j_vnk] <= pivot_vnk
idx_vnk++
swap_vnk(marks_vnk[j_vnk], marks_vnk[idx_vnk])
END IF
END FOR
idx_vnk++
swap_vnk(marks_vnk[idx_vnk], marks_vnk[end_vnk])
RETURN idx_vnk
END FUNCTION

FUNCTION swap_vnk(a_vnk, b_vnk)
Swap values
Print current array
END FUNCTION

Print marks_vnk (After Sorting)

Free marks_vnk

END
```
---

## 📌 Dry Run Example

### Input:
Number of marks = 5  
Random marks generated: `45, 78, 12, 90, 56`

### Sorting Steps (Quick Sort):

1. Pivot = 56  
   - Partition: `[45, 12, 56, 90, 78]`  
2. Left subarray `[45, 12]` pivot = 12  
   - Partition: `[12, 45]`  
3. Right subarray `[90, 78]` pivot = 78  
   - Partition: `[78, 90]`  
---

## 📌 C++ Program

```c
#include <iostream>
#include <cstdlib>
using namespace std;

void quickSort_vnk(int* marks_vnk, int start_vnk, int end_vnk, int size_vnk);
int partition_vnk(int* marks_vnk, int start_vnk, int end_vnk, int size_vnk);
void swap_vnk(int* a_vnk, int* b_vnk, int* marks_vnk, int size_vnk);

int main() {
    int size_vnk, start_vnk = 0;
    int* marks_vnk;

    cout << "Enter the number of student marks to be sorted: ";
    cin >> size_vnk;

    marks_vnk = new int[size_vnk];

    for (int i_vnk = 0; i_vnk < size_vnk; i_vnk++) {
        marks_vnk[i_vnk] = rand() % 100;
    }

    cout << "\nBefore quick sort:\n";
    for (int i_vnk = 0; i_vnk < size_vnk; i_vnk++) {
        cout << marks_vnk[i_vnk] << "\t";
    }
    cout << "\n\n--- Sorting Steps ---\n";
    quickSort_vnk(marks_vnk, start_vnk, size_vnk - 1, size_vnk);

    cout << "\nAfter quick sort:\n";
    for (int i_vnk = 0; i_vnk < size_vnk; i_vnk++) {
        cout << marks_vnk[i_vnk] << "\t";
    }

    delete[] marks_vnk;
    marks_vnk = nullptr;
    return 0;
}

void quickSort_vnk(int* marks_vnk, int start_vnk, int end_vnk, int size_vnk) {
    if (start_vnk < end_vnk) {
        int pivotIdx_vnk = partition_vnk(marks_vnk, start_vnk, end_vnk, size_vnk);
        quickSort_vnk(marks_vnk, start_vnk, pivotIdx_vnk - 1, size_vnk);
        quickSort_vnk(marks_vnk, pivotIdx_vnk + 1, end_vnk, size_vnk);
    }
}

int partition_vnk(int* marks_vnk, int start_vnk, int end_vnk, int size_vnk) {
    int pivot_vnk = marks_vnk[end_vnk];
    int idx_vnk = start_vnk - 1;

    for (int j_vnk = start_vnk; j_vnk < end_vnk; j_vnk++) {
        if (marks_vnk[j_vnk] <= pivot_vnk) {
            idx_vnk++;
            swap_vnk(&marks_vnk[j_vnk], &marks_vnk[idx_vnk], marks_vnk, size_vnk);
        }
    }
    idx_vnk++;
    swap_vnk(&marks_vnk[idx_vnk], &marks_vnk[end_vnk], marks_vnk, size_vnk);
    return idx_vnk;
}

void swap_vnk(int* a_vnk, int* b_vnk, int* marks_vnk, int size_vnk) {
    int temp_vnk = *a_vnk;
    *a_vnk = *b_vnk;
    *b_vnk = temp_vnk;

    for (int i_vnk = 0; i_vnk < size_vnk; i_vnk++)
        cout << marks_vnk[i_vnk] << "\t";
    cout << endl;
}
## output

Enter the number of student marks to be sorted: 5

before quick sort:
45	78	12	90	56	

--- Sorting Steps ---
45	78	12	90	56	
45	12	78	90	56	
12	45	78	90	56	
12	45	78	56	90	
12	45	56	78	90	

After quick sort
12	45	56	78	90

![img alt](https://github.com/vijay1234nkanade-boop/Bubble-Sort-Quick-Sort/blob/main/WhatsApp%20Image%202025-09-22%20at%2013.06.08_7c27fafe.jpg?raw=true)

![img alt](https://github.com/vijay1234nkanade-boop/Bubble-Sort-Quick-Sort/blob/main/WhatsApp%20Image%202025-09-22%20at%2013.09.52_b581f700.jpg?raw=true)

