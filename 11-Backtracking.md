# Backtracking (Orqaga Qaytish)

## Kirish

Backtracking - bu barcha mumkin bo'lgan yechimlarni qidirish algoritmi. Agar yechim topilmasa yoki yechim noto'g'ri bo'lsa, orqaga qaytib boshqa variantni sinab ko'radi.

## Asosiy Kontseptsiyalar

### Qanday Ishlaydi:
1. **Choose**: Variantni tanlash
2. **Explore**: Rekursiv ravishda davom ettirish
3. **Unchoose**: Agar yechim topilmasa, orqaga qaytish (backtrack)

### Asosiy Pattern:
```java
public void backtrack(parameters) {
    // Base case
    if (isSolution()) {
        addToResult();
        return;
    }
    
    // Try all possibilities
    for (each possibility) {
        // Choose
        makeChoice();
        
        // Explore
        backtrack(updatedParameters);
        
        // Unchoose (Backtrack)
        undoChoice();
    }
}
```

## LeetCode Masalalari

### Masala 1: Subsets (Medium)
**Muammo**: Barcha subsetlarni toping.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, 
                          List<Integer> current, 
                          List<List<Integer>> result) {
        // Har bir bosqichda joriy yechimni qo'shish
        result.add(new ArrayList<>(current));
        
        for (int i = start; i < nums.length; i++) {
            // Choose
            current.add(nums[i]);
            
            // Explore
            backtrack(nums, i + 1, current, result);
            
            // Unchoose
            current.remove(current.size() - 1);
        }
    }
}
```

**Murakkablik**: 
- Time: O(2^n * n)
- Space: O(n)

---

### Masala 2: Combination Sum (Medium)
**Muammo**: Target sum ni yaratish uchun barcha kombinatsiyalarni toping.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int target, int start,
                          List<Integer> current, 
                          List<List<Integer>> result) {
        if (target == 0) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        if (target < 0) {
            return;
        }
        
        for (int i = start; i < candidates.length; i++) {
            current.add(candidates[i]);
            backtrack(candidates, target - candidates[i], i, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

**Murakkablik**: 
- Time: O(2^target)
- Space: O(target)

---

### Masala 3: Permutations (Medium)
**Muammo**: Barcha permutatsiyalarni toping.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, List<Integer> current,
                          List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int num : nums) {
            if (current.contains(num)) {
                continue;
            }
            
            current.add(num);
            backtrack(nums, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

**Optimized (Boolean array):**
```java
import java.util.*;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), new boolean[nums.length], result);
        return result;
    }
    
    private void backtrack(int[] nums, List<Integer> current,
                          boolean[] used, 
                          List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            
            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, current, used, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

**Murakkablik**: 
- Time: O(n! * n)
- Space: O(n)

---

### Masala 4: N-Queens (Hard)
**Muammo**: N x N doskada N ta ferzni joylashtiring.

```java
import java.util.*;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];
        
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }
        
        backtrack(board, 0, result);
        return result;
    }
    
    private void backtrack(char[][] board, int row, 
                          List<List<String>> result) {
        if (row == board.length) {
            result.add(construct(board));
            return;
        }
        
        for (int col = 0; col < board.length; col++) {
            if (isValid(board, row, col)) {
                board[row][col] = 'Q';
                backtrack(board, row + 1, result);
                board[row][col] = '.';
            }
        }
    }
    
    private boolean isValid(char[][] board, int row, int col) {
        // Ustun tekshirish
        for (int i = 0; i < row; i++) {
            if (board[i][col] == 'Q') {
                return false;
            }
        }
        
        // Diagonal tekshirish (yuqori chap)
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }
        
        // Diagonal tekshirish (yuqori o'ng)
        for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }
        
        return true;
    }
    
    private List<String> construct(char[][] board) {
        List<String> result = new ArrayList<>();
        for (char[] row : board) {
            result.add(new String(row));
        }
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(N!)
- Space: O(N²)

---

### Masala 5: Word Search (Medium)
**Muammo**: Grid da so'z topiladimi?

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int rows = board.length;
        int cols = board[0].length;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (backtrack(board, word, i, j, 0)) {
                    return true;
                }
            }
        }
        
        return false;
    }
    
    private boolean backtrack(char[][] board, String word, 
                             int row, int col, int index) {
        if (index == word.length()) {
            return true;
        }
        
        if (row < 0 || row >= board.length || 
            col < 0 || col >= board[0].length || 
            board[row][col] != word.charAt(index)) {
            return false;
        }
        
        char temp = board[row][col];
        board[row][col] = '#'; // Visited
        
        boolean found = backtrack(board, word, row + 1, col, index + 1) ||
                       backtrack(board, word, row - 1, col, index + 1) ||
                       backtrack(board, word, row, col + 1, index + 1) ||
                       backtrack(board, word, row, col - 1, index + 1);
        
        board[row][col] = temp; // Backtrack
        
        return found;
    }
}
```

**Murakkablik**: 
- Time: O(m * n * 4^L) - L so'z uzunligi
- Space: O(L)

---

### Masala 6: Palindrome Partitioning (Medium)
**Muammo**: String ni palindrome qismlarga bo'ling.

```java
import java.util.*;

class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(String s, int start, 
                          List<String> current,
                          List<List<String>> result) {
        if (start == s.length()) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int end = start + 1; end <= s.length(); end++) {
            String substring = s.substring(start, end);
            if (isPalindrome(substring)) {
                current.add(substring);
                backtrack(s, end, current, result);
                current.remove(current.size() - 1);
            }
        }
    }
    
    private boolean isPalindrome(String s) {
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
}
```

**Murakkablik**: 
- Time: O(2^n * n)
- Space: O(n)

---

### Masala 7: Generate Parentheses (Medium)
**Muammo**: N juft qavslarni to'g'ri yaratish.

```java
import java.util.*;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack("", 0, 0, n, result);
        return result;
    }
    
    private void backtrack(String current, int open, int close, int n,
                          List<String> result) {
        if (current.length() == n * 2) {
            result.add(current);
            return;
        }
        
        if (open < n) {
            backtrack(current + "(", open + 1, close, n, result);
        }
        
        if (close < open) {
            backtrack(current + ")", open, close + 1, n, result);
        }
    }
}
```

**Murakkablik**: 
- Time: O(4^n / √n)
- Space: O(n)

---

### Masala 8: Sudoku Solver (Hard)
**Muammo**: Sudoku ni yeching.

```java
class Solution {
    public void solveSudoku(char[][] board) {
        solve(board);
    }
    
    private boolean solve(char[][] board) {
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                if (board[i][j] == '.') {
                    for (char c = '1'; c <= '9'; c++) {
                        if (isValid(board, i, j, c)) {
                            board[i][j] = c;
                            
                            if (solve(board)) {
                                return true;
                            }
                            
                            board[i][j] = '.'; // Backtrack
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
    
    private boolean isValid(char[][] board, int row, int col, char c) {
        for (int i = 0; i < 9; i++) {
            // Row check
            if (board[row][i] == c) return false;
            // Column check
            if (board[i][col] == c) return false;
            // Box check
            if (board[3 * (row / 3) + i / 3][3 * (col / 3) + i % 3] == c) {
                return false;
            }
        }
        return true;
    }
}
```

**Murakkablik**: 
- Time: O(9^m) - m bo'sh hujayralar
- Space: O(1)

---

## Backtracking Pattern'lari

### Pattern 1: Subset/Combination
```java
backtrack(nums, i + 1, current, result); // Keyingi elementdan boshlash
```

### Pattern 2: Permutation
```java
for (int i = 0; i < nums.length; i++) {
    if (used[i]) continue;
    used[i] = true;
    backtrack(...);
    used[i] = false;
}
```

### Pattern 3: Constraint Satisfaction
```java
if (isValid(...)) {
    makeChoice();
    backtrack(...);
    undoChoice();
}
```

## Amaliy Maslahatlar

1. **Base Case**: Yechim topilganda
2. **Pruning**: Noto'g'ri yechimlarni tezroq tashlash
3. **State Restoration**: Backtrack da holatni tiklash
4. **Memoization**: Ba'zi hollarda ishlatish mumkin
5. **Order Matters**: Permutation vs Combination

## Qo'shimcha Masalalar

- Letter Combinations of a Phone Number (Medium)
- Restore IP Addresses (Medium)
- Combination Sum II (Medium)
- Permutations II (Medium)
- Word Search II (Hard)
- Remove Invalid Parentheses (Hard)
