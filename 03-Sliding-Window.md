# Sliding Window (Siljuvchi Oyna)

## Kirish

Sliding Window - bu massiv yoki string ustida ishlaydigan samarali algoritm texnikasi. Bu texnika ketma-ket elementlar to'plamini (window) harakatlantirish orqali masalani hal qiladi.

## Asosiy Kontseptsiyalar

### Fixed Size Window (O'zgarmas o'lcham)
Oyna o'lchami doimiy bo'ladi.

### Variable Size Window (O'zgaruvchan o'lcham)
Oyna o'lchami masala shartlariga qarab o'zgaradi.

## Asosiy Pattern

```java
int left = 0;
for (int right = 0; right < arr.length; right++) {
    // Oynaga yangi element qo'shish
    window.add(arr[right]);
    
    // Oyna shartlarni qanoatlantirmay qolsa
    while (window shartlarni qanoatlantirmaydi) {
        // Oynadan chap elementni olib tashlash
        window.remove(arr[left]);
        left++;
    }
    
    // Natijani yangilash
    updateResult();
}
```

## Misollar

### Misol 1: Fixed Size Window - Maximum Sum
K uzunlikdagi oynada maksimal yig'indini topish:

```java
public int maxSumSubarray(int[] arr, int k) {
    int maxSum = 0;
    int windowSum = 0;
    
    // Birinchi oynani yaratish
    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }
    maxSum = windowSum;
    
    // Oynani siljitish
    for (int i = k; i < arr.length; i++) {
        windowSum = windowSum - arr[i - k] + arr[i];
        maxSum = Math.max(maxSum, windowSum);
    }
    
    return maxSum;
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

## LeetCode Masalalari

### Masala 1: Maximum Average Subarray I (Easy)
**Muammo**: K uzunlikdagi qism massivning maksimal o'rtacha qiymatini toping.

```java
class Solution {
    public double findMaxAverage(int[] nums, int k) {
        int windowSum = 0;
        
        // Birinchi oynani yaratish
        for (int i = 0; i < k; i++) {
            windowSum += nums[i];
        }
        
        int maxSum = windowSum;
        
        // Oynani siljitish
        for (int i = k; i < nums.length; i++) {
            windowSum = windowSum - nums[i - k] + nums[i];
            maxSum = Math.max(maxSum, windowSum);
        }
        
        return (double) maxSum / k;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 2: Longest Substring Without Repeating Characters (Medium)
**Muammo**: Takrorlanmas belgilar bilan eng uzun qismni toping.

```java
import java.util.*;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> window = new HashSet<>();
        int left = 0;
        int maxLen = 0;
        
        for (int right = 0; right < s.length(); right++) {
            // Takrorlanish bo'lsa, chap tomondan olib tashlash
            while (window.contains(s.charAt(right))) {
                window.remove(s.charAt(left));
                left++;
            }
            
            window.add(s.charAt(right));
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(min(n, m)) - m alfavit o'lchami

---

### Masala 3: Minimum Window Substring (Hard)
**Muammo**: T stringda S stringning barcha belgilarini o'z ichiga olgan eng kichik qismni toping.

```java
import java.util.*;

class Solution {
    public String minWindow(String s, String t) {
        if (s.length() < t.length()) return "";
        
        Map<Character, Integer> need = new HashMap<>();
        Map<Character, Integer> window = new HashMap<>();
        
        // T string belgilarini hisoblash
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }
        
        int left = 0;
        int right = 0;
        int valid = 0; // Qancha belgi yetarli
        int start = 0;
        int minLen = Integer.MAX_VALUE;
        
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            
            // Oynaga qo'shish
            if (need.containsKey(c)) {
                window.put(c, window.getOrDefault(c, 0) + 1);
                if (window.get(c).equals(need.get(c))) {
                    valid++;
                }
            }
            
            // Barcha belgilar yetarli bo'lganda
            while (valid == need.size()) {
                // Eng kichik oynani yangilash
                if (right - left < minLen) {
                    start = left;
                    minLen = right - left;
                }
                
                char d = s.charAt(left);
                left++;
                
                // Oynadan olib tashlash
                if (need.containsKey(d)) {
                    if (window.get(d).equals(need.get(d))) {
                        valid--;
                    }
                    window.put(d, window.get(d) - 1);
                }
            }
        }
        
        return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
    }
}
```

**Murakkablik**: 
- Time: O(|s| + |t|)
- Space: O(|s| + |t|)

---

### Masala 4: Longest Repeating Character Replacement (Medium)
**Muammo**: K ta o'zgartirish bilan eng uzun bir xil belgilar qatorini toping.

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int left = 0;
        int maxCount = 0;
        int maxLen = 0;
        
        for (int right = 0; right < s.length(); right++) {
            count[s.charAt(right) - 'A']++;
            maxCount = Math.max(maxCount, count[s.charAt(right) - 'A']);
            
            // Oyna haqiqiy bo'lmaganda (o'zgartirishlar yetarli emas)
            if (right - left + 1 - maxCount > k) {
                count[s.charAt(left) - 'A']--;
                left++;
            }
            
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 5: Permutation in String (Medium)
**Muammo**: S2 stringda S1 stringning permutation'i bor-yo'qligini tekshiring.

```java
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        if (s1.length() > s2.length()) return false;
        
        int[] s1Count = new int[26];
        int[] s2Count = new int[26];
        
        // Birinchi oynani yaratish
        for (int i = 0; i < s1.length(); i++) {
            s1Count[s1.charAt(i) - 'a']++;
            s2Count[s2.charAt(i) - 'a']++;
        }
        
        if (matches(s1Count, s2Count)) {
            return true;
        }
        
        // Oynani siljitish
        for (int i = s1.length(); i < s2.length(); i++) {
            s2Count[s2.charAt(i) - 'a']++;
            s2Count[s2.charAt(i - s1.length()) - 'a']--;
            
            if (matches(s1Count, s2Count)) {
                return true;
            }
        }
        
        return false;
    }
    
    private boolean matches(int[] s1Count, int[] s2Count) {
        for (int i = 0; i < 26; i++) {
            if (s1Count[i] != s2Count[i]) {
                return false;
            }
        }
        return true;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 6: Maximum Number of Vowels in a Substring (Medium)
**Muammo**: K uzunlikdagi qismda maksimal unli harflar sonini toping.

```java
class Solution {
    public int maxVowels(String s, int k) {
        Set<Character> vowels = Set.of('a', 'e', 'i', 'o', 'u');
        int maxVowels = 0;
        int vowelCount = 0;
        
        // Birinchi oynani yaratish
        for (int i = 0; i < k; i++) {
            if (vowels.contains(s.charAt(i))) {
                vowelCount++;
            }
        }
        maxVowels = vowelCount;
        
        // Oynani siljitish
        for (int i = k; i < s.length(); i++) {
            if (vowels.contains(s.charAt(i - k))) {
                vowelCount--;
            }
            if (vowels.contains(s.charAt(i))) {
                vowelCount++;
            }
            maxVowels = Math.max(maxVowels, vowelCount);
        }
        
        return maxVowels;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

## Sliding Window Pattern'lari

### Pattern 1: Fixed Size Window
```java
// Oynani yaratish
for (int i = 0; i < k; i++) {
    // Element qo'shish
}

// Oynani siljitish
for (int i = k; i < n; i++) {
    // Eski elementni olib tashlash
    // Yangi elementni qo'shish
}
```

### Pattern 2: Variable Size Window (Expand & Shrink)
```java
int left = 0;
for (int right = 0; right < n; right++) {
    // Expand: element qo'shish
    while (shart buzilgan) {
        // Shrink: element olib tashlash
        left++;
    }
    // Natijani yangilash
}
```

## Amaliy Maslahatlar

1. **Fixed window**: O'lcham ma'lum bo'lsa, birinchi oynani yaratib keyin siljitish
2. **Variable window**: Expand va shrink qilish
3. **HashSet/HashMap**: Oynada elementlarni kuzatish uchun
4. **Optimization**: Keraksiz hisob-kitoblarni qayta ishlatish

## Qo'shimcha Masalalar

- Subarray Sum Equals K (Medium)
- Fruit Into Baskets (Medium)
- Longest Substring with At Most K Distinct Characters (Medium)
- Minimum Size Subarray Sum (Medium)
- Sliding Window Maximum (Hard)

