# Binary Tree (Ikkilik Daraxt)

## Kirish

Binary Tree - bu har bir node da ko'pi bilan 2 ta farzand (child) bo'lgan daraxt tuzilmasi. Bu eng muhim ma'lumotlar tuzilmalaridan biri.

## Asosiy Kontseptsiyalar

### Node Strukturasi:
```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    
    TreeNode(int val) {
        this.val = val;
        this.left = null;
        this.right = null;
    }
}
```

### Binary Tree Turlari:
1. **Full Binary Tree**: Har bir node 0 yoki 2 ta farzandga ega
2. **Complete Binary Tree**: Barcha darajalar to'ldirilgan, oxirgi daraja chapdan o'ngga
3. **Perfect Binary Tree**: Barcha node lar 2 ta farzandga ega
4. **Balanced Binary Tree**: Chap va o'ng qismlar balansi 1 dan oshmaydi
5. **Binary Search Tree (BST)**: Har bir node ning chap qismi kichik, o'ng qismi katta

## Tree Traversal (Daraxtni ko'rib chiqish)

### 1. Depth-First Search (DFS)

#### Preorder (Root → Left → Right)
```java
public void preorder(TreeNode root) {
    if (root == null) return;
    
    System.out.print(root.val + " ");
    preorder(root.left);
    preorder(root.right);
}
```

#### Inorder (Left → Root → Right)
```java
public void inorder(TreeNode root) {
    if (root == null) return;
    
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}
```

#### Postorder (Left → Right → Root)
```java
public void postorder(TreeNode root) {
    if (root == null) return;
    
    postorder(root.left);
    postorder(root.right);
    System.out.print(root.val + " ");
}
```

### 2. Breadth-First Search (BFS) / Level Order
```java
import java.util.*;

public void levelOrder(TreeNode root) {
    if (root == null) return;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        System.out.print(node.val + " ");
        
        if (node.left != null) {
            queue.offer(node.left);
        }
        if (node.right != null) {
            queue.offer(node.right);
        }
    }
}
```

## LeetCode Masalalari

### Masala 1: Maximum Depth of Binary Tree (Easy)
**Muammo**: Binary Tree ning maksimal chuqurligini toping.

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        
        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);
        
        return Math.max(leftDepth, rightDepth) + 1;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h) - h daraxt balandligi

---

### Masala 2: Same Tree (Easy)
**Muammo**: Ikkita daraxt bir xil ekanligini tekshiring.

```java
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }
        
        if (p == null || q == null) {
            return false;
        }
        
        if (p.val != q.val) {
            return false;
        }
        
        return isSameTree(p.left, q.left) && 
               isSameTree(p.right, q.right);
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 3: Invert Binary Tree (Easy)
**Muammo**: Binary Tree ni aylantiring (mirror).

```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        
        TreeNode left = invertTree(root.left);
        TreeNode right = invertTree(root.right);
        
        root.left = right;
        root.right = left;
        
        return root;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 4: Binary Tree Level Order Traversal (Medium)
**Muammo**: Daraxtni daraja bo'yicha ko'rsating.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            List<Integer> level = new ArrayList<>();
            
            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();
                level.add(node.val);
                
                if (node.left != null) {
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    queue.offer(node.right);
                }
            }
            
            result.add(level);
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 5: Validate Binary Search Tree (Medium)
**Muammo**: Daraxt BST ekanligini tekshiring.

```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return validate(root, null, null);
    }
    
    private boolean validate(TreeNode node, Integer min, Integer max) {
        if (node == null) {
            return true;
        }
        
        if ((min != null && node.val <= min) || 
            (max != null && node.val >= max)) {
            return false;
        }
        
        return validate(node.left, min, node.val) && 
               validate(node.right, node.val, max);
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 6: Path Sum (Easy)
**Muammo**: Root dan leaf gacha bo'lgan yo'lda target sum bor-yo'qligini tekshiring.

```java
class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) {
            return false;
        }
        
        if (root.left == null && root.right == null) {
            return root.val == targetSum;
        }
        
        return hasPathSum(root.left, targetSum - root.val) || 
               hasPathSum(root.right, targetSum - root.val);
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 7: Construct Binary Tree from Preorder and Inorder (Medium)
**Muammo**: Preorder va Inorder traversal dan daraxt yarating.

```java
import java.util.*;

class Solution {
    private Map<Integer, Integer> inorderMap;
    private int preorderIndex;
    
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        inorderMap = new HashMap<>();
        for (int i = 0; i < inorder.length; i++) {
            inorderMap.put(inorder[i], i);
        }
        preorderIndex = 0;
        
        return build(preorder, 0, inorder.length - 1);
    }
    
    private TreeNode build(int[] preorder, int left, int right) {
        if (left > right) {
            return null;
        }
        
        int rootValue = preorder[preorderIndex++];
        TreeNode root = new TreeNode(rootValue);
        
        int inorderIndex = inorderMap.get(rootValue);
        
        root.left = build(preorder, left, inorderIndex - 1);
        root.right = build(preorder, inorderIndex + 1, right);
        
        return root;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 8: Binary Tree Maximum Path Sum (Hard)
**Muammo**: Daraxtda maksimal yo'l yig'indisini toping.

```java
class Solution {
    private int maxSum = Integer.MIN_VALUE;
    
    public int maxPathSum(TreeNode root) {
        maxGain(root);
        return maxSum;
    }
    
    private int maxGain(TreeNode node) {
        if (node == null) {
            return 0;
        }
        
        int leftGain = Math.max(maxGain(node.left), 0);
        int rightGain = Math.max(maxGain(node.right), 0);
        
        int currentPathSum = node.val + leftGain + rightGain;
        maxSum = Math.max(maxSum, currentPathSum);
        
        return node.val + Math.max(leftGain, rightGain);
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 9: Lowest Common Ancestor (Medium)
**Muammo**: Ikkita node ning eng past umumiy ajdodini toping.

```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) {
            return root;
        }
        
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        
        if (left != null && right != null) {
            return root;
        }
        
        return left != null ? left : right;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(h)

---

### Masala 10: Serialize and Deserialize Binary Tree (Hard)
**Muammo**: Daraxtni string ga va string dan daraxtga aylantiring.

```java
import java.util.*;

public class Codec {
    public String serialize(TreeNode root) {
        if (root == null) {
            return "null";
        }
        
        return root.val + "," + 
               serialize(root.left) + "," + 
               serialize(root.right);
    }
    
    public TreeNode deserialize(String data) {
        Queue<String> queue = new LinkedList<>(Arrays.asList(data.split(",")));
        return deserializeHelper(queue);
    }
    
    private TreeNode deserializeHelper(Queue<String> queue) {
        String val = queue.poll();
        
        if (val.equals("null")) {
            return null;
        }
        
        TreeNode node = new TreeNode(Integer.parseInt(val));
        node.left = deserializeHelper(queue);
        node.right = deserializeHelper(queue);
        
        return node;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

## Binary Search Tree (BST)

### BST Xususiyatlari:
- Chap qismdagi barcha node lar root dan kichik
- O'ng qismdagi barcha node lar root dan katta
- Har bir qism ham BST

### BST da Qidirish:
```java
public TreeNode searchBST(TreeNode root, int val) {
    if (root == null || root.val == val) {
        return root;
    }
    
    if (val < root.val) {
        return searchBST(root.left, val);
    } else {
        return searchBST(root.right, val);
    }
}
```

## Amaliy Maslahatlar

1. **Recursion**: Daraxt masalalarida ko'p ishlatiladi
2. **Base Case**: Null tekshirish muhim
3. **DFS vs BFS**: Masalaga qarab tanlash
4. **Helper Functions**: Murakkab masalalarda yordamchi funksiyalar
5. **Path Problems**: Leaf node larni tekshirish

## Qo'shimcha Masalalar

- Symmetric Tree (Easy)
- Binary Tree Right Side View (Medium)
- Count Good Nodes (Medium)
- Diameter of Binary Tree (Easy)
- Subtree of Another Tree (Easy)
- Kth Smallest Element in BST (Medium)
- Delete Node in BST (Medium)
