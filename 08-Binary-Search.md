# Binary Search (Ikkilik Qidiruv)

## Kirish

Binary Search - bu tartiblangan (sorted) massivda element qidirish algoritmi. Bu algoritm O(log n) vaqtda ishlaydi va juda samarali.

## Asosiy Kontseptsiyalar

### Qanday Ishlaydi:
1. Massivni ikki qismga bo'lish
2. Middle elementni target bilan solishtirish
3. Agar teng bo'lsa - topildi
4. Agar target kichik bo'lsa - chap qismda qidirish
5. Agar target katta bo'lsa - o'ng qismda qidirish

### Asosiy Pattern:
```java
public int binarySearch(int[] nums, int target) {
    int left = 0;
    int right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return -1; // Topilmadi
}
```

## Muhim Nuanslar

### 1. Overflow Xavfi
```java
// Yomon: Overflow bo'lishi mumkin
int mid = (left + right) / 2;

// Yaxshi: Overflow dan saqlanadi
int mid = left + (right - left) / 2;
```

### 2. Loop Shartlari
- `left <= right`: Oddiy qidiruv
- `left < right`: Ba'zi variant masalalarida

### 3. Boundary Updates
- `left = mid + 1`: Mid ni o'z ichiga olmaydi
- `right = mid - 1`: Mid ni o'z ichiga olmaydi
- `right = mid`: Ba'zi variant masalalarida

## LeetCode Masalalari

### Masala 1: Binary Search (Easy)
**Muammo**: Tartiblangan massivda target ni toping.

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return -1;
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 2: Search Insert Position (Easy)
**Muammo**: Target ni qo'yish kerak bo'lgan pozitsiyani toping.

```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return left;
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 3: Find First and Last Position (Medium)
**Muammo**: Target ning birinchi va oxirgi pozitsiyalarini toping.

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int[] result = {-1, -1};
        
        int first = findFirst(nums, target);
        if (first == -1) {
            return result;
        }
        
        result[0] = first;
        result[1] = findLast(nums, target);
        
        return result;
    }
    
    private int findFirst(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                result = mid;
                right = mid - 1; // Yana chapda qidirish
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return result;
    }
    
    private int findLast(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                result = mid;
                left = mid + 1; // Yana o'ngda qidirish
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 4: Search in Rotated Sorted Array (Medium)
**Muammo**: Aylantirilgan tartiblangan massivda qidirish.

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                return mid;
            }
            
            // Chap qism tartiblangan
            if (nums[left] <= nums[mid]) {
                if (target >= nums[left] && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } 
            // O'ng qism tartiblangan
            else {
                if (target > nums[mid] && target <= nums[right]) {
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
        }
        
        return -1;
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 5: Find Minimum in Rotated Sorted Array (Medium)
**Muammo**: Aylantirilgan massivda minimum elementni toping.

```java
class Solution {
    public int findMin(int[] nums) {
        int left = 0;
        int right = nums.length - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            // O'ng qismda minimum
            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } 
            // Chap qismda yoki mid da minimum
            else {
                right = mid;
            }
        }
        
        return nums[left];
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 6: Search a 2D Matrix (Medium)
**Muammo**: 2D tartiblangan matritsada qidirish.

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length;
        int n = matrix[0].length;
        
        int left = 0;
        int right = m * n - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            int row = mid / n;
            int col = mid % n;
            
            if (matrix[row][col] == target) {
                return true;
            } else if (matrix[row][col] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return false;
    }
}
```

**Murakkablik**: 
- Time: O(log(m*n))
- Space: O(1)

---

### Masala 7: Koko Eating Bananas (Medium)
**Muammo**: Koko bananlarni H soatda yeyishi kerak. Eng kichik tezlikni toping.

```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = getMax(piles);
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (canFinish(piles, mid, h)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        
        return left;
    }
    
    private boolean canFinish(int[] piles, int speed, int h) {
        int hours = 0;
        for (int pile : piles) {
            hours += (pile + speed - 1) / speed; // Ceiling division
        }
        return hours <= h;
    }
    
    private int getMax(int[] piles) {
        int max = 0;
        for (int pile : piles) {
            max = Math.max(max, pile);
        }
        return max;
    }
}
```

**Murakkablik**: 
- Time: O(n * log(max(piles)))
- Space: O(1)

---

### Masala 8: Find Peak Element (Medium)
**Muammo**: Peak elementni toping (qo'shnilaridan katta).

```java
class Solution {
    public int findPeakElement(int[] nums) {
        int left = 0;
        int right = nums.length - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            // Peak o'ngda
            if (nums[mid] < nums[mid + 1]) {
                left = mid + 1;
            } 
            // Peak chapda yoki mid da
            else {
                right = mid;
            }
        }
        
        return left;
    }
}
```

**Murakkablik**: 
- Time: O(log n)
- Space: O(1)

---

### Masala 9: Time Based Key-Value Store (Medium)
**Muammo**: Vaqt asosida kalit-qiymat saqlash.

```java
import java.util.*;

class TimeMap {
    private Map<String, List<Pair<Integer, String>>> map;
    
    public TimeMap() {
        map = new HashMap<>();
    }
    
    public void set(String key, String value, int timestamp) {
        map.putIfAbsent(key, new ArrayList<>());
        map.get(key).add(new Pair<>(timestamp, value));
    }
    
    public String get(String key, int timestamp) {
        if (!map.containsKey(key)) {
            return "";
        }
        
        List<Pair<Integer, String>> list = map.get(key);
        int left = 0;
        int right = list.size() - 1;
        String result = "";
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (list.get(mid).getKey() <= timestamp) {
                result = list.get(mid).getValue();
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(log n) get uchun
- Space: O(n)

---

## Binary Search Pattern'lari

### Pattern 1: Oddiy Qidiruv
```java
while (left <= right) {
    int mid = left + (right - left) / 2;
    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
```

### Pattern 2: Birinchi/Oxirgi Pozitsiya
```java
// Birinchi pozitsiya
if (nums[mid] == target) {
    result = mid;
    right = mid - 1; // Yana qidirish
}

// Oxirgi pozitsiya
if (nums[mid] == target) {
    result = mid;
    left = mid + 1; // Yana qidirish
}
```

### Pattern 3: Binary Search on Answer
```java
int left = minAnswer;
int right = maxAnswer;

while (left < right) {
    int mid = left + (right - left) / 2;
    if (isValid(mid)) {
        right = mid;
    } else {
        left = mid + 1;
    }
}
```

## Amaliy Maslahatlar

1. **Overflow**: `left + (right - left) / 2` ishlatish
2. **Boundary**: Loop shartlarini to'g'ri tanlash
3. **Edge Cases**: Bo'sh massiv, bitta element
4. **Rotated Array**: Qaysi qism tartiblanganligini aniqlash
5. **Answer Space**: Binary search on answer pattern

## Qo'shimcha Masalalar

- Sqrt(x) (Easy)
- Valid Perfect Square (Easy)
- Guess Number Higher or Lower (Easy)
- Find Smallest Letter Greater Than Target (Easy)
- Capacity To Ship Packages (Medium)
- Split Array Largest Sum (Hard)
- Median of Two Sorted Arrays (Hard)
