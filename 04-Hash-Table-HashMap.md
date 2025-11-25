# Hash Table / HashMap

## Kirish

Hash Table (Hash Jadval) yoki HashMap - bu kalit-qiymat (key-value) juftliklarini saqlash uchun ishlatiladigan ma'lumotlar tuzilmasi. Bu O(1) o'rtacha vaqtda qidiruv, qo'shish va o'chirish operatsiyalarini ta'minlaydi.

## Asosiy Kontseptsiyalar

### Hash Function (Hash Funksiyasi)
Kalitni indeksga aylantiruvchi funksiya.

### Collision (To'qnashuv)
Ikki xil kalit bir xil hash qiymatiga ega bo'lishi.

### Collision Resolution (To'qnashuvni hal qilish)
- **Chaining**: Har bir slot'da ro'yxat saqlash
- **Open Addressing**: Boshqa slot qidirish

## Java'da HashMap

### Asosiy operatsiyalar:

```java
import java.util.HashMap;
import java.util.Map;

// HashMap yaratish
Map<String, Integer> map = new HashMap<>();

// Element qo'shish
map.put("apple", 1);
map.put("banana", 2);

// Element olish
int value = map.get("apple");  // 1

// Mavjudligini tekshirish
boolean exists = map.containsKey("apple");  // true

// Element o'chirish
map.remove("apple");

// O'lcham
int size = map.size();

// Barcha kalitlar
Set<String> keys = map.keySet();

// Barcha qiymatlar
Collection<Integer> values = map.values();

// Barcha juftliklar
Set<Map.Entry<String, Integer>> entries = map.entrySet();
```

## LeetCode Masalalari

### Masala 1: Two Sum (Easy)
**Muammo**: Berilgan massivda ikkita sonning yig'indisi target ga teng bo'ladigan indekslarni toping.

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

### Masala 2: Group Anagrams (Medium)
**Muammo**: Anagramlarni guruhlang.

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> map = new HashMap<>();
        
        for (String str : strs) {
            // String ni sort qilish va kalit sifatida ishlatish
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
- Time: O(n * k log k) - k string uzunligi
- Space: O(n * k)

---

### Masala 3: Contains Duplicate (Easy)
**Muammo**: Massivda takrorlanish bor-yo'qligini tekshiring.

```java
import java.util.HashSet;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        HashSet<Integer> set = new HashSet<>();
        
        for (int num : nums) {
            if (set.contains(num)) {
                return true;
            }
            set.add(num);
        }
        
        return false;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 4: Longest Consecutive Sequence (Medium)
**Muammo**: Eng uzun ketma-ket ketma-ketlikni toping.

```java
import java.util.HashSet;

class Solution {
    public int longestConsecutive(int[] nums) {
        HashSet<Integer> set = new HashSet<>();
        
        // Barcha sonlarni set ga qo'shish
        for (int num : nums) {
            set.add(num);
        }
        
        int maxLen = 0;
        
        for (int num : set) {
            // Faqat ketma-ketlikning boshlanishini tekshirish
            if (!set.contains(num - 1)) {
                int currentNum = num;
                int currentLen = 1;
                
                // Ketma-ketlikni davom ettirish
                while (set.contains(currentNum + 1)) {
                    currentNum++;
                    currentLen++;
                }
                
                maxLen = Math.max(maxLen, currentLen);
            }
        }
        
        return maxLen;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 5: Subarray Sum Equals K (Medium)
**Muammo**: Yig'indisi K ga teng bo'lgan qism massivlar sonini toping.

```java
import java.util.HashMap;

class Solution {
    public int subarraySum(int[] nums, int k) {
        HashMap<Integer, Integer> map = new HashMap<>();
        map.put(0, 1); // Boshlang'ich sum = 0
        
        int count = 0;
        int sum = 0;
        
        for (int num : nums) {
            sum += num;
            
            // Agar (sum - k) mavjud bo'lsa, demak sum - (sum - k) = k
            if (map.containsKey(sum - k)) {
                count += map.get(sum - k);
            }
            
            map.put(sum, map.getOrDefault(sum, 0) + 1);
        }
        
        return count;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 6: First Unique Character in a String (Easy)
**Muammo**: Stringda birinchi takrorlanmagan belgini toping.

```java
import java.util.HashMap;

class Solution {
    public int firstUniqChar(String s) {
        HashMap<Character, Integer> map = new HashMap<>();
        
        // Har bir belgi necha marta takrorlanishini hisoblash
        for (char c : s.toCharArray()) {
            map.put(c, map.getOrDefault(c, 0) + 1);
        }
        
        // Birinchi takrorlanmagan belgini topish
        for (int i = 0; i < s.length(); i++) {
            if (map.get(s.charAt(i)) == 1) {
                return i;
            }
        }
        
        return -1;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1) - faqat 26 ta harf bo'lishi mumkin

---

### Masala 7: Design HashMap (Easy)
**Muammo**: HashMap ni o'zingiz yarating.

```java
class MyHashMap {
    private static final int SIZE = 10000;
    private Node[] buckets;
    
    private class Node {
        int key;
        int value;
        Node next;
        
        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }
    
    public MyHashMap() {
        buckets = new Node[SIZE];
    }
    
    private int getIndex(int key) {
        return key % SIZE;
    }
    
    public void put(int key, int value) {
        int index = getIndex(key);
        Node node = buckets[index];
        
        // Mavjud node ni qidirish
        while (node != null) {
            if (node.key == key) {
                node.value = value;
                return;
            }
            node = node.next;
        }
        
        // Yangi node qo'shish
        Node newNode = new Node(key, value);
        newNode.next = buckets[index];
        buckets[index] = newNode;
    }
    
    public int get(int key) {
        int index = getIndex(key);
        Node node = buckets[index];
        
        while (node != null) {
            if (node.key == key) {
                return node.value;
            }
            node = node.next;
        }
        
        return -1;
    }
    
    public void remove(int key) {
        int index = getIndex(key);
        Node node = buckets[index];
        
        if (node == null) return;
        
        if (node.key == key) {
            buckets[index] = node.next;
            return;
        }
        
        while (node.next != null) {
            if (node.next.key == key) {
                node.next = node.next.next;
                return;
            }
            node = node.next;
        }
    }
}
```

**Murakkablik**: 
- Time: O(1) o'rtacha, O(n) eng yomon holat
- Space: O(n)

---

### Masala 8: Top K Frequent Elements (Medium)
**Muammo**: Eng ko'p takrorlanuvchi K ta elementni toping.

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        // Har bir element necha marta takrorlanishini hisoblash
        HashMap<Integer, Integer> count = new HashMap<>();
        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }
        
        // Priority Queue - eng ko'p takrorlanuvchilar uchun
        PriorityQueue<Map.Entry<Integer, Integer>> pq = 
            new PriorityQueue<>((a, b) -> a.getValue() - b.getValue());
        
        for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
            pq.offer(entry);
            if (pq.size() > k) {
                pq.poll();
            }
        }
        
        int[] result = new int[k];
        for (int i = k - 1; i >= 0; i--) {
            result[i] = pq.poll().getKey();
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n log k)
- Space: O(n)

---

## HashMap Pattern'lari

### Pattern 1: Frequency Counting
```java
HashMap<Integer, Integer> freq = new HashMap<>();
for (int num : nums) {
    freq.put(num, freq.getOrDefault(num, 0) + 1);
}
```

### Pattern 2: Prefix Sum
```java
HashMap<Integer, Integer> prefixSum = new HashMap<>();
prefixSum.put(0, 1);
int sum = 0;
for (int num : nums) {
    sum += num;
    // sum - k ni qidirish
}
```

### Pattern 3: Two Pass
```java
// Birinchi pass: ma'lumotlarni to'plash
// Ikkinchi pass: natijani topish
```

## Amaliy Maslahatlar

1. **getOrDefault()**: NullPointerException dan saqlanish
2. **putIfAbsent()**: Faqat mavjud bo'lmasa qo'shish
3. **EntrySet iteration**: Kalit va qiymat bilan ishlash
4. **HashSet**: Faqat kalitlar kerak bo'lsa

## Qo'shimcha Masalalar

- Valid Anagram (Easy)
- Ransom Note (Easy)
- Word Pattern (Easy)
- Isomorphic Strings (Easy)
- Design HashSet (Easy)
- Insert Delete GetRandom O(1) (Medium)
- LRU Cache (Medium)

