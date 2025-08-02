# 🔄 Rotate Array (Stack + Queue Approach)

This C++ program rotates the elements of an array to the right by `k` steps using **stack** and **queue** data structures.

---

## 💡 Problem Statement

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative.

### 📥 Input Example
```cpp
nums = [1, 2, 3, 4, 5, 6, 7], k = 3
````

### 📤 Output Example

```cpp
[5, 6, 7, 1, 2, 3, 4]
```

---

## 🚀 Approach: Stack + Queue

We use the stack to reverse access elements from the end, and a queue to reorder them for final assignment.

### 🧩 Steps:

1. **Push all elements into a stack** (so we can access from end).
2. **Pop `k` elements** from the stack and push them into a queue (these will go to the front).
3. Push remaining elements from the stack (in correct order) into a **temporary stack**, then into the queue.
4. **Reassign all elements** from the queue back to the original `nums` array.

---

## 🧾 Code

```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int n = nums.size();
        k = k % n; // Normalize if k > n

        stack<int> st;
        for (int i = n - 1; i >= 0; --i) {
            st.push(nums[i]);
        }

        queue<int> q;

        // Step 1: Move last k elements to front
        for (int i = 0; i < k; ++i) {
            q.push(st.top());
            st.pop();
        }

        // Step 2: Move remaining elements
        stack<int> temp;
        while (!st.empty()) {
            temp.push(st.top());
            st.pop();
        }
        while (!temp.empty()) {
            q.push(temp.top());
            temp.pop();
        }

        // Step 3: Refill the nums array
        int i = 0;
        while (!q.empty()) {
            nums[i++] = q.front();
            q.pop();
        }
    }
};
```

---

## 🧠 Time and Space Complexity

| Metric           | Complexity |
| ---------------- | ---------- |
| Time Complexity  | `O(n)`     |
| Space Complexity | `O(n)`     |

> `n` is the number of elements in the array.

---

## 🛠️ How to Use

1. Include the `Solution` class in your C++ project.
2. Call `rotate(nums, k)` on your array.
3. The rotation is performed **in-place**.

---

## 📌 Note

* This solution is more educational and demonstrates data structure usage.
* For **optimal space**, consider the **in-place reverse algorithm**.

---

## 📚 Related Topics

* Arrays
* Stacks
* Queues
* Modulo Arithmetic

---

## ✨ Author

Gadieen Khemkaar


