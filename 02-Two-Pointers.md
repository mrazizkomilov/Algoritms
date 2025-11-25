# Two Pointers (Ikki Ko'rsatkich)

## Kirish

Two Pointers - bu algoritm texnikasi bo'lib, massiv yoki ro'yxatda ikki ko'rsatkich (pointer) yordamida masalani hal qilish. Bu texnika ko'pincha O(n²) yechimni O(n) ga kamaytirishga yordam beradi.

## Asosiy Kontseptsiyalar

### 1. Opposite Ends (Qarama-qarshi uchlardan)
Ikki ko'rsatkich massivning boshidan va oxiridan boshlanadi va markazga qarab harakatlanadi.

### 2. Same Direction (Bir yo'nalishda)
Ikki ko'rsatkich bir yo'nalishda harakatlanadi, lekin turli tezlikda yoki turli shartlar bilan.

## Misollar

### Misol 1: Reverse Array
Massivni teskari tartibga keltirish:

```java
public void reverseArray(int[] arr) {
    int left = 0;
    int right = arr.length - 1;
    
    while (left < right) {
        // Elementlarni almashtirish
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        
        left++;
        right--;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Misol 2: Palindrome Tekshirish
String palindrome ekanligini tekshirish:

```java
public boolean isPalindrome(String s) {
    int left = 0;
    int right = s.length() - 1;
    
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    
    return true;
}
```

---

## LeetCode Masalalari

### Masala 1: Two Sum II - Input Array Is Sorted (Easy)
**Muammo**: Tartiblangan massivda ikkita sonning yig'indisi target ga teng bo'ladigan indekslarni toping.

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;
        
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            
            if (sum == target) {
                return new int[]{left + 1, right + 1}; // 1-indexed
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
        
        return new int[]{};
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 2: Valid Palindrome (Easy)
**Muammo**: String palindrome ekanligini tekshiring (faqat alfanumerik belgilar).

```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;
        
        while (left < right) {
            // Alphanumeric bo'lmagan belgilarni o'tkazib yuborish
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
                left++;
            }
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
                right--;
            }
            
            if (Character.toLowerCase(s.charAt(left)) != 
                Character.toLowerCase(s.charAt(right))) {
                return false;
            }
            
            left++;
            right--;
        }
        
        return true;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 3: Container With Most Water (Medium)
**Muammo**: Eng ko'p suv sig'adigan konteynerni toping.

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int maxArea = 0;
        
        while (left < right) {
            int width = right - left;
            int minHeight = Math.min(height[left], height[right]);
            int area = width * minHeight;
            maxArea = Math.max(maxArea, area);
            
            // Kichik balandlikka ega tomonni harakatlantirish
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        
        return maxArea;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 4: 3Sum (Medium)
**Muammo**: Uchta sonning yig'indisi 0 ga teng bo'ladigan barcha kombinatsiyalarni toping.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        
        for (int i = 0; i < nums.length - 2; i++) {
            // Duplicate larni o'tkazib yuborish
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            
            int left = i + 1;
            int right = nums.length - 1;
            
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                
                if (sum == 0) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    
                    // Duplicate larni o'tkazib yuborish
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++;
                    }
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--;
                    }
                    
                    left++;
                    right--;
                } else if (sum < 0) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n²)
- Space: O(1) - result ro'yxatini hisoblamasak

---

### Masala 5: Trapping Rain Water (Hard)
**Muammo**: Yomg'ir suvini qancha to'planishini hisoblang.

```java
class Solution {
    public int trap(int[] height) {
        if (height.length == 0) return 0;
        
        int left = 0;
        int right = height.length - 1;
        int leftMax = 0;
        int rightMax = 0;
        int water = 0;
        
        while (left < right) {
            if (height[left] < height[right]) {
                if (height[left] >= leftMax) {
                    leftMax = height[left];
                } else {
                    water += leftMax - height[left];
                }
                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }
                right--;
            }
        }
        
        return water;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 6: Remove Duplicates from Sorted Array (Easy)
**Muammo**: Tartiblangan massivdan takrorlanishlarni olib tashlang.

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) return 0;
        
        int slow = 0;
        
        for (int fast = 1; fast < nums.length; fast++) {
            if (nums[fast] != nums[slow]) {
                slow++;
                nums[slow] = nums[fast];
            }
        }
        
        return slow + 1;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

## Two Pointers Pattern'lari

### Pattern 1: Opposite Ends
```java
int left = 0;
int right = arr.length - 1;
while (left < right) {
    // Logic
    left++;
    right--;
}
```

### Pattern 2: Fast and Slow
```java
int slow = 0;
for (int fast = 0; fast < arr.length; fast++) {
    if (condition) {
        arr[slow] = arr[fast];
        slow++;
    }
}
```

### Pattern 3: Sliding Window (Two Pointers bilan)
```java
int left = 0;
for (int right = 0; right < arr.length; right++) {
    // Add arr[right] to window
    while (window invalid) {
        // Remove arr[left] from window
        left++;
    }
    // Update result
}
```

## Amaliy Maslahatlar

1. **Tartiblangan massivlar**: Two pointers ko'pincha tartiblangan massivlarda samarali
2. **Palindrome masalalar**: Opposite ends pattern ishlatish
3. **Duplicate olib tashlash**: Fast-slow pointer pattern
4. **Sum masalalar**: Target sum bilan solishtirish

## Qo'shimcha Masalalar

- Move Zeroes (Easy)
- Squares of a Sorted Array (Easy)
- Reverse Words in a String (Medium)
- 4Sum (Medium)
- Partition Labels (Medium)

