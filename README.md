# LBYARCH FINAL PROJECT - DAXPY
Submitted by: Paul Powell Radam S30D
## Project Overview
This project implements DAXPY in C and x86-64 assembly language. Both will be compared with its execution time (only the kernel portion is measured) and both outputs are compared for correctness check.

The DAXPY function performs the following operation:

Z[i] = A * X[i] + Y[i]

## Comparative Execution Time
Both kernels were executed 30 times with the vector size n = { $2^{20}$, $2^{24}$, $2^{29}$} where the average execution time is computed.

The scalar variable A was initialized with the value of 5.0, while X and Y are initialized with values from 0 to n-1.

The output of the C kernel is stored in Z_c, while the output of the kernel x86-64 is stored in Z_asm.

The outputs are compared to determine the correctness of the kernels.

### Debug Mode
Vector Size: $2^{20}$
- C: 0.0022 seconds
- x86-64: 0.001267 seconds

Vector Size: $2^{24}$
- C: 0.0364 seconds
- x86-64: 0.021233 seconds

Vector Size: $2^{29}$
- C: 2.282367 seconds
- x86-64: 1.198333 seconds

### Release Mode
Vector Size: $2^{20}$
- C: 0.001033 seconds
- x86-64: 0.001167 seconds

Vector Size: $2^{24}$
- C: 0.021767 seconds
- x86-64: 0.022967 seconds

Vector Size: $2^{29}$
- C: 1.114733 seconds
- x86-64: 1.164133 seconds

### Analysis
In Debug Mode, the x86-64 kernel consistently outperformed the C kernel and the gap increases as the vector size increase. While in the Release Mode, the C kernel performed slightly better than the x86-64 kernel even as the vectore size increase. The performance difference of C is likely attributed to the compiler optimization which x86-64 did not benefit as much as we can see the values in both debug mode and release mode are relatively close.

## Program Output
### Debug Mode
Vector Size: $2^{20}$
![debug_20](screenshots/debug_20.png)

Vector Size: $2^{24}$
![debug_24](screenshots/debug_24.png)

Vector Size: $2^{29}$
![debug_29](screenshots/debug_29.png)

### Release Mode
Vector Size: $2^{20}$
![release_20](screenshots/release_20.png)

Vector Size: $2^{24}$
![release_24](screenshots/release_24.png)

Vector Size: $2^{29}$
![release_29](screenshots/release_29.png)

## Video Demonstration
[Video Demonstration](https://youtu.be/zFvBbWybpcE)




