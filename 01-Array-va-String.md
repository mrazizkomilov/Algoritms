# Array va String

## Kirish

Array (massiv) va String (qator) - bu dasturlashda eng asosiy ma'lumotlar tuzilmalaridan biri. Ular bir xil turdagi elementlarni ketma-ket saqlash uchun ishlatiladi.

## Array (Massiv)

Array - bu bir xil turdagi elementlarning ketma-ket joylashgan to'plami.

### Asosiy xususiyatlar:
- **Indekslash**: Elementlarga indeks orqali kirish (0 dan boshlanadi)
- **O'lcham**: Array o'lchami o'zgarmas (fixed size)
- **Xotira**: Elementlar qo'shni xotira joylarida saqlanadi

### Java'da Array yaratish:

```java
// Array e'lon qilish
int[] arr = new int[5];  // 5 ta element uchun joy ajratish
int[] arr2 = {1, 2, 3, 4, 5};  // To'g'ridan-to'g'ri qiymatlar bilan

// Elementlarga kirish
int first = arr2[0];  // 1
int last = arr2[4];   // 5
```

## String (Qator)

String - bu belgilar ketma-ketligi. Java'da String immutable (o'zgarmas) obyekt.

### Asosiy xususiyatlar:
- **Immutable**: String yaratilgandan keyin o'zgartirib bo'lmaydi
- **Metodlar**: length(), charAt(), substring(), indexOf() va boshqalar
- **Taqqoslash**: equals() metodidan foydalanish kerak, == emas

### Java'da String ishlash:

```java
String str = "Hello";
int len = str.length();           // 5
char ch = str.charAt(0);          // 'H'
String sub = str.substring(1, 3); // "el"
```

## LeetCode Masalalari

### Masala 1: Two Sum (Easy)
**Muammo**: Berilgan massivda ikkita sonning yig'indisi target ga teng bo'ladigan indekslarni toping.

**Yechim 1: Brute Force (O(n²))**
```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }
        return new int[]{};
    }
}
```

**Yechim 2: HashMap (O(n))**
```java
import java.util.HashMap;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        HashMap<Integer, Integer> map = new HashMap<>();
        
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (map.containsKey(complement)) {
                return new int[]{map.get(complement), i};
            }
            map.put(nums[i], i);
        }
        
        return new int[]{};
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 2: Best Time to Buy and Sell Stock (Easy)
**Muammo**: Aksiyalarni sotib olish va sotish uchun eng yaxshi vaqtni toping.

```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;
        
        for (int price : prices) {
            if (price < minPrice) {
                minPrice = price;
            } else if (price - minPrice > maxProfit) {
                maxProfit = price - minPrice;
            }
        }
        
        return maxProfit;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 3: Valid Anagram (Easy)
**Muammo**: Ikki string anagram ekanligini tekshiring.

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }
        
        int[] count = new int[26];
        
        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i) - 'a']++;
            count[t.charAt(i) - 'a']--;
        }
        
        for (int c : count) {
            if (c != 0) {
                return false;
            }
        }
        
        return true;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1) - faqat 26 ta element

---

### Masala 4: Group Anagrams (Medium)
**Muammo**: Anagramlarni guruhlang.

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> map = new HashMap<>();
        
        for (String str : strs) {
            char[] chars = str.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            
            map.putIfAbsent(key, new ArrayList<>());
            map.get(key).add(str);
        }
        
        return new ArrayList<>(map.values());
    }
}
```

**Murakkablik**: 
- Time: O(n * k log k) - bu yerda k - string uzunligi
- Space: O(n * k)

---

### Masala 5: Longest Substring Without Repeating Characters (Medium)
**Muammo**: Takrorlanmas belgilar bilan eng uzun qismni toping.

```java
import java.util.*;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> set = new HashSet<>();
        int left = 0;
        int maxLen = 0;
        
        for (int right = 0; right < s.length(); right++) {
            while (set.contains(s.charAt(right))) {
                set.remove(s.charAt(left));
                left++;
            }
            set.add(s.charAt(right));
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(min(n, m)) - bu yerda m - alfavit o'lchami

---

## Amaliy Maslahatlar

1. **Array traversal**: For loop yoki for-each loop ishlatish
2. **String manipulation**: StringBuilder ishlatish (ko'p o'zgarishlar bo'lsa)
3. **Indeks tekshirish**: Array bounds tekshirish
4. **Null tekshirish**: Null pointer exception dan saqlanish

## Qo'shimcha Masalalar

- Contains Duplicate (Easy)
- Product of Array Except Self (Medium)
- Encode and Decode Strings (Medium)
- Reverse String (Easy)
- Valid Palindrome (Easy)

