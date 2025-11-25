# Dynamic Programming (Dinamik Dasturlash)

## Kirish

Dynamic Programming (DP) - bu murakkab masalalarni kichikroq subproblemlarga bo'lib, har bir subproblemni bir marta yechib, natijani saqlash orqali hal qilish texnikasi.

## Asosiy Kontseptsiyalar

### DP Xususiyatlari:
1. **Overlapping Subproblems**: Bir xil subproblemlar takrorlanadi
2. **Optimal Substructure**: Optimal yechim subproblemlar optimal yechimlaridan tuziladi

### DP Yondashuvlari:
1. **Top-Down (Memoization)**: Rekursiya + memoization
2. **Bottom-Up (Tabulation)**: Iterativ, jadval to'ldirish

## Asosiy Pattern

### 1. Fibonacci (Oddiy Misol)
```java
// Top-Down
Map<Integer, Integer> memo = new HashMap<>();
public int fib(int n) {
    if (n <= 1) return n;
    if (memo.containsKey(n)) return memo.get(n);
    
    memo.put(n, fib(n-1) + fib(n-2));
    return memo.get(n);
}

// Bottom-Up
public int fib(int n) {
    if (n <= 1) return n;
    
    int[] dp = new int[n + 1];
    dp[0] = 0;
    dp[1] = 1;
    
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }
    
    return dp[n];
}
```

## LeetCode Masalalari

### Masala 1: Climbing Stairs (Easy)
**Muammo**: N bosqichga chiqish usullari soni (1 yoki 2 bosqich).

```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        
        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;
        
        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i-1] + dp[i-2];
        }
        
        return dp[n];
    }
}
```

**Optimization (Space O(1)):**
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        
        int first = 1;
        int second = 2;
        
        for (int i = 3; i <= n; i++) {
            int third = first + second;
            first = second;
            second = third;
        }
        
        return second;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1) optimized

---

### Masala 2: House Robber (Medium)
**Muammo**: Qo'shni uylarni talashmasdan maksimal pul yig'ish.

```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length == 0) return 0;
        if (nums.length == 1) return nums[0];
        
        int[] dp = new int[nums.length];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);
        
        for (int i = 2; i < nums.length; i++) {
            dp[i] = Math.max(dp[i-1], dp[i-2] + nums[i]);
        }
        
        return dp[nums.length - 1];
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n), O(1) ga optimizatsiya qilish mumkin

---

### Masala 3: Coin Change (Medium)
**Muammo**: Target sum ni yaratish uchun eng kam tanga soni.

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);
        dp[0] = 0;
        
        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }
        
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

**Murakkablik**: 
- Time: O(amount * coins.length)
- Space: O(amount)

---

### Masala 4: Longest Increasing Subsequence (Medium)
**Muammo**: Eng uzun o'suvchi ketma-ketlik.

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int[] dp = new int[nums.length];
        Arrays.fill(dp, 1);
        
        int maxLen = 1;
        
        for (int i = 1; i < nums.length; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] < nums[i]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }
            maxLen = Math.max(maxLen, dp[i]);
        }
        
        return maxLen;
    }
}
```

**Murakkablik**: 
- Time: O(n²)
- Space: O(n)

---

### Masala 5: Unique Paths (Medium)
**Muammo**: Grid da yuqori chapdan pastki o'ngga nechta yo'l bor?

```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];
        
        // Birinchi qator va ustun 1
        for (int i = 0; i < m; i++) {
            dp[i][0] = 1;
        }
        for (int j = 0; j < n; j++) {
            dp[0][j] = 1;
        }
        
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i-1][j] + dp[i][j-1];
            }
        }
        
        return dp[m-1][n-1];
    }
}
```

**Murakkablik**: 
- Time: O(m * n)
- Space: O(m * n), O(n) ga optimizatsiya qilish mumkin

---

### Masala 6: Edit Distance (Hard)
**Muammo**: Bir string ni ikkinchisiga aylantirish uchun minimal operatsiyalar.

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length();
        int n = word2.length();
        
        int[][] dp = new int[m + 1][n + 1];
        
        // Base cases
        for (int i = 0; i <= m; i++) {
            dp[i][0] = i;
        }
        for (int j = 0; j <= n; j++) {
            dp[0][j] = j;
        }
        
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (word1.charAt(i-1) == word2.charAt(j-1)) {
                    dp[i][j] = dp[i-1][j-1];
                } else {
                    dp[i][j] = 1 + Math.min(
                        dp[i-1][j],      // Delete
                        Math.min(
                            dp[i][j-1],  // Insert
                            dp[i-1][j-1] // Replace
                        )
                    );
                }
            }
        }
        
        return dp[m][n];
    }
}
```

**Murakkablik**: 
- Time: O(m * n)
- Space: O(m * n)

---

### Masala 7: Maximum Product Subarray (Medium)
**Muammo**: Qism massivning maksimal ko'paytmasini toping.

```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxSoFar = nums[0];
        int minSoFar = nums[0];
        int result = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            int temp = maxSoFar;
            
            maxSoFar = Math.max(nums[i], 
                Math.max(maxSoFar * nums[i], minSoFar * nums[i]));
            minSoFar = Math.min(nums[i], 
                Math.min(temp * nums[i], minSoFar * nums[i]));
            
            result = Math.max(result, maxSoFar);
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 8: Decode Ways (Medium)
**Muammo**: Raqamlar ketma-ketligini nechta usulda dekodlash mumkin?

```java
class Solution {
    public int numDecodings(String s) {
        if (s == null || s.length() == 0 || s.charAt(0) == '0') {
            return 0;
        }
        
        int n = s.length();
        int[] dp = new int[n + 1];
        dp[0] = 1;
        dp[1] = s.charAt(0) != '0' ? 1 : 0;
        
        for (int i = 2; i <= n; i++) {
            int oneDigit = Integer.parseInt(s.substring(i-1, i));
            int twoDigits = Integer.parseInt(s.substring(i-2, i));
            
            if (oneDigit >= 1 && oneDigit <= 9) {
                dp[i] += dp[i-1];
            }
            
            if (twoDigits >= 10 && twoDigits <= 26) {
                dp[i] += dp[i-2];
            }
        }
        
        return dp[n];
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 9: Word Break (Medium)
**Muammo**: String ni dictionary so'zlaridan yaratish mumkinmi?

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> wordSet = new HashSet<>(wordDict);
        boolean[] dp = new boolean[s.length() + 1];
        dp[0] = true;
        
        for (int i = 1; i <= s.length(); i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && wordSet.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        
        return dp[s.length()];
    }
}
```

**Murakkablik**: 
- Time: O(n³) - substring O(n)
- Space: O(n)

---

### Masala 10: Longest Common Subsequence (Medium)
**Muammo**: Ikkita string ning eng uzun umumiy ketma-ketligi.

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        
        int[][] dp = new int[m + 1][n + 1];
        
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i-1) == text2.charAt(j-1)) {
                    dp[i][j] = dp[i-1][j-1] + 1;
                } else {
                    dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
                }
            }
        }
        
        return dp[m][n];
    }
}
```

**Murakkablik**: 
- Time: O(m * n)
- Space: O(m * n)

---

## DP Pattern'lari

### Pattern 1: 1D DP
```java
int[] dp = new int[n + 1];
dp[0] = baseCase;
for (int i = 1; i <= n; i++) {
    dp[i] = calculate(dp, i);
}
```

### Pattern 2: 2D DP
```java
int[][] dp = new int[m + 1][n + 1];
// Base cases
for (int i = 1; i <= m; i++) {
    for (int j = 1; j <= n; j++) {
        dp[i][j] = calculate(dp, i, j);
    }
}
```

### Pattern 3: State Machine
```java
// Ko'p state lar bilan
int[][] dp = new int[n][k];
// Har bir state uchun transition
```

## Amaliy Maslahatlar

1. **State Definition**: DP[i] nimani anglatishini aniqlash
2. **Base Cases**: Dastlabki qiymatlar
3. **Transition**: Qanday hisoblash
4. **Space Optimization**: Faqat kerakli qiymatlarni saqlash
5. **Memoization**: Top-down yondashuvda

## Qo'shimcha Masalalar

- Best Time to Buy and Sell Stock (Easy)
- Maximum Subarray (Easy)
- Partition Equal Subset Sum (Medium)
- Target Sum (Medium)
- Palindromic Substrings (Medium)
- Burst Balloons (Hard)
- Regular Expression Matching (Hard)
