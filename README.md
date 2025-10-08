# C1M1_PEREZ - Statistical Analysis in C

**Author:** Keana Perez  
**Date:** October 2025  

---

## 📘 Project Overview
This project is part of Coursera’s *Introduction to Embedded Systems Software and Development Environments* course.  
The program performs basic statistical analysis on an array of unsigned char data items.  

The implemented C functions calculate and display:
- Minimum value  
- Maximum value  
- Mean value  
- Median value  

Additionally, the array is sorted in descending order (largest to smallest), and all results are printed in a formatted output.

---

## 📂 Project Files
| File | Description |
|------|--------------|
| **stats.c** | Implementation file containing all function definitions and the main program. |
| **stats.h** | Header file declaring the function prototypes used in `stats.c`. |
| **README.md** | This file — describes the project, author, and compilation instructions. |

---

## 🧩 Implemented Functions
| Function Name | Description |
|----------------|-------------|
| `print_statistics()` | Prints the statistics (min, max, mean, median) of the array. |
| `print_array()` | Displays all elements of the array in a formatted view. |
| `find_median()` | Returns the median value of the array. |
| `find_mean()` | Returns the mean (average) value of the array. |
| `find_maximum()` | Finds and returns the maximum value in the array. |
| `find_minimum()` | Finds and returns the minimum value in the array. |
| `sort_array()` | Sorts the array from largest to smallest. |
| `main()` | Entry point that demonstrates all functions using a sample dataset. |

---

## ⚙️ Compilation and Execution
You can compile and run the code using **GCC** (MinGW-w64) on Windows or Linux.

### **Windows (VS Code Terminal)**
```bash
gcc stats.c -o stats
./stats
