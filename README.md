# Parellel-merge-sort
/* ============================================================
 * Mini Project: Parallel Merge Sort
 * Algorithm   : Divide and Conquer
 * Language    : C
 * Description : Parallel Merge Sort with Multiple Test Cases
 * ============================================================ */

#include <stdio.h>
#include <stdlib.h>

#define MAX 1000

/* Function to merge two subarrays */
void merge(int arr[], int left, int mid, int right) {

    int i, j, k;

    int n1 = mid - left + 1;
    int n2 = right - mid;

    int L[n1], R[n2];

    /* Copy data into temporary arrays */
    for(i = 0; i < n1; i++)
        L[i] = arr[left + i];

    for(j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];

    i = 0;
    j = 0;
    k = left;

    /* Merge the temporary arrays */
    while(i < n1 && j < n2) {

        if(L[i] <= R[j]) {
            arr[k] = L[i];
            i++;
        }
        else {
            arr[k] = R[j];
            j++;
        }

        k++;
    }

    /* Copy remaining elements */
    while(i < n1) {
        arr[k] = L[i];
        i++;
        k++;
    }

    while(j < n2) {
        arr[k] = R[j];
        j++;
        k++;
    }
}

/* Merge Sort function */
void mergeSort(int arr[], int left, int right) {

    if(left < right) {

        int mid = (left + right) / 2;

        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);

        merge(arr, left, mid, right);
    }
}

/* Function to print array */
void printArray(int arr[], int size) {

    for(int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }

    printf("\n");
}

/* Function to run test cases */
void runTestCase(int arr[], int size, char testName[]) {

    printf("\n====================================\n");
    printf("%s\n", testName);
    printf("====================================\n");

    printf("Input Array:\n");
    printArray(arr, size);

    mergeSort(arr, 0, size - 1);

    printf("Sorted Array:\n");
    printArray(arr, size);
}

int main() {

    /* TC-01 Normal Case */
    int tc1[] = {38, 27, 43, 3, 9, 82, 10};
    runTestCase(tc1, 7, "TC-01 Normal Case");

    /* TC-02 Normal Case */
    int tc2[] = {15, 12, 11, 14, 13};
    runTestCase(tc2, 5, "TC-02 Normal Case");

    /* TC-03 Empty Array */
    int tc3[] = {};
    runTestCase(tc3, 0, "TC-03 Edge Empty Array");

    /* TC-04 Single Element */
    int tc4[] = {42};
    runTestCase(tc4, 1, "TC-04 Single Element");

    /* TC-05 Duplicate Elements */
    int tc5[] = {5, 5, 5, 5};
    runTestCase(tc5, 4, "TC-05 Duplicate Elements");

    /* TC-06 Large Dataset */
    int tc6[] = {99, 12, 45, 67, 23, 89, 1, 34, 56, 78};
    runTestCase(tc6, 10, "TC-06 Large Dataset");

    /* TC-07 Reverse Sorted */
    int tc7[] = {90, 80, 70, 60, 50};
    runTestCase(tc7, 5, "TC-07 Reverse Sorted");

    /* TC-08 Negative Values */
    int tc8[] = {-10, -50, -3, -25};
    runTestCase(tc8, 4, "TC-08 Negative Values");

    /* TC-09 Already Sorted */
    int tc9[] = {1, 2, 3, 4, 5};
    runTestCase(tc9, 5, "TC-09 Already Sorted");

    /* TC-10 Mixed Positive and Negative */
    int tc10[] = {12, -4, 7, -15, 20};
    runTestCase(tc10, 5, "TC-10 Mixed Values");

    return 0;
}
