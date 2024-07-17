### Time Complexity: 
It is a simple measurement of how fast the time taken by a program grows, if the input increases. Few of the highly used notations are as below:
| Big O notation | Description | E.g scenario |
|----------|----------|----------|
| O(1)    | where #iterations are constant and not dependent on data size  | --  |
| O(logn)    | where with each iteration the size reduces by 2  | binary search  |
| O(n)    | --  | a simple for loop  |
| O(nlogn)    | --   | sorting   |
| O(n^2)    | --   | for loop inside a for loop   |
| O(2^n)   | recursion where each iteration leads to two more iteration   | f(n) = f(n-1) + f(n-2)  |
| O(3^n)    | recursion where each iteration leads to three more iteration   | f(n) = f(n-1) + f(n-2) + f(n-3)   |
| O(!n)   | --   | --   |

Note: For high value of n => `1 < log(n) < n < nlog(n) < n^2 < 2^n <3^n < !n` . Thus the complexity also increases in same order.

Few examples:
```
int a = 0, b = 0;
for (i = 0; i < N; i++) {  
     a = a + Math.random();
}  
for (j = 0; j < M; j++) {  
    b = b + Math.random();  
}
```
Time Complexity: O(n+m)

***
```
for (int i = 0; i < n / 2; i++){  
    for (int j = 1; j + n / 2 <= n; j++){  
        for (int k = 1; k <= n; k = k * 2){  
            System.out.print(""Hi"");  
        }
    }
}
```

Time Complexity: O(n^2logn)

***
```
for(int i=0;i*i<n;i++)  
    System.out.print(""Hi"");
```
Time Complexity: O(root(n))

***
```
int i = 1;  
    while (i < n) {  
        int j = n;  
        while (j > 0) {  
            j = j / 2;  
        }  
        i = i * 2;  
    }  
```
Time Complexity: O(logn*logn) 

***
```
int a = 0;  
for (i = 0; i < N; i++) {  
    for (j = N; j > i; j--) {  
        a = a + i + j;  
    }  
}  
```
Time Complexity: O(n * (n + 1) / 2) => O(n^2)

***
```
int i, j, k = 0;  
for (i = n / 2; i <= n; i++) {  
    for (j = 2; j <= n; j = j * 2) {  
        k = k + n / 2;  
    }  
}  
```
Time Complexity: O(nlogn)

***
```
for(int i=1;i<n;i++){  
i*=k;  
}  
```
Time Complexity: O(logn with base k)

***
```
for (let i = 0; i < n; ++i) {  
    console.log(i);  
}  
```
Time Complexity: O(n)

***
```
for (let i = 0; i < n; ++i) {  
    for (let j = 0; j < n; ++j) {  
        console.log(i, j);  
    }  
}  
```
Time Complexity: O(n²)

***
```
for (let i = 1; i < n; i *= 2) {  
    console.log(i);  
}  
```
Time Complexity: O(log n)

***
```
// search an element in an array  
// list is already sorted  
function search (list, item, start, end) {  
    if (start > end) {  
        return false;  
    }  
    const mid = Math.floor((start + end) / 2);  
    if (list[mid] < item) {  
        return search(list, item, mid + 1, end);  
    }  
    if (list[mid] > item) {  
        return search(list, item, start, mid - 1);  
    }  
    return true;  
}  
```
Time Complexity: O(log n)

***
```
// Fibonacci of nth element  
function fibonacci (n) {  
    if (n <= 1) {  
        return 1;  
    }  
    return fibonacci(n - 1) + fibonacci(n - 2);  
}  
```
Time Complexity: O(2^n)

***
