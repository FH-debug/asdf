Array Fundamentals: The Building Block

## 1. Definition and Core Properties

**Structure:** An array organizes data as a collection of elements, all accessible through a numerical position known as an index (starting from 0).

**Memory Efficiency:**
Arrays are stored in memory as a single, uninterrupted (contiguous) block. This allocation is highly efficient, both in terms of memory usage and access time.

**Data Type Restriction:** Arrays are generally restricted to storing data of the same type (e.g., all integers).

**Reason for Restriction:** This strict typing allows the compiler/interpreter to allocate a uniform amount of memory for every element and quickly calculate the precise memory address of any element simply by knowing its index and the size of the data type.

## 2. Static vs. Dynamic Size

**Static Size (The "Static Array" Focus):** The size of a traditional array must be decided when the array is created and cannot be changed afterward.

**Python's Flexibility:** Python's built-in list is a more powerful, dynamic data structure that supports resizing.

## ⚙️ Time Complexity of Basic Array Operations (Crucial Concept)

Understanding the time complexity (Big O Notation) of array operations is the most important takeaway from this discussion, as it dictates when you should use an array.

| Operation | Explanation | Time Complexity (Big O) |
|-----------|-------------|------------------------|
| Reading/Accessing | Retrieving the value at a specific index. | O(1) (Constant Time) |
| Inserting (at the end) | Adding an element to the next available spot. | O(1) (Constant Time) |
| Inserting (in the middle) | Adding an element and shifting all subsequent elements to the right. | O(N) (Linear Time) |
| Deleting (in the middle) | Removing an element and shifting all subsequent elements to the left. | O(N) (Linear Time) |
| Deleting (at the end) | Removing the last element (most efficient). | O(1) (Constant Time) |
| Searching (Unsorted) | Checking every element until the item is found (Simple Search). | O(N) (Linear Time) |
| Searching (Sorted) | Using an algorithm like Binary Search. | O($\log\text{N}$) (Logarithmic Time) |

## Array Operations and Programming Pillars

### 1. Efficient Deletion in Unsorted Arrays (Revisiting O(1))

**Goal:** Achieve $\text{O}(1)$ deletion.

**Method:** To remove an element at index $i$ in an unsorted array where order does not matter:
1. Swap the element at index $i$ with the last entry in the array.
2. Remove the element at the last position.

**Advantage:** This avoids the $\text{O}(\text{N})$ cost of shifting elements, making deletion as fast as $\text{O}(1)$.

### 2. Encapsulation (Protecting Data Integrity)

**The Need:** When the logical size of an array is tracked separately (not as an integral part of the data structure), it creates a dangerous opportunity for errors.

**Encapsulation:** This principle requires that the data (the array elements) and the methods that operate on that data (like insertion or deletion, which also update the size) are bundled together. The size attribute should ideally only be modifiable internally by the array's own methods, thus guaranteeing data integrity.

## 🛠️ Exercises: Code for Min/Max Retrieval

The code exercises below demonstrate the O(N) time complexity search required for the Selection Sort algorithm, where every element must be checked.

### Exercise 2.2: Find Both Min and Max Simultaneously

The goal is to reduce the constant factor in the overall time complexity ($\text{O}(\text{N})$).

**Advantage:** By checking both min_value and max_value inside the same loop, you perform two checks per element, resulting in approximately $2\text{N}$ comparisons in total, compared to $4\text{N}$ if you wrote two separate loops ($\approx 2\text{N}$ total loops). This is a practical improvement in efficiency.

**Python**
```python
def find_min_and_max(array):
    # Initializes min/max with the first element
    min_value = array[0]
    max_value = array[0]
    
    for i in range (1, len(array)):
        # Two checks inside one loop (O(N) operation)
        if array[i] < min_value:
            min_value = array[i]
        
        if array[i] > max_value: 
            max_value = array[i]
            
    return min_value, max_value
```
