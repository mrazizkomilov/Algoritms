# Linked List (Bog'langan Ro'yxat)

## Kirish

Linked List - bu elementlar ketma-ketligi bo'lib, har bir element (node) ma'lumot va keyingi elementga havola (pointer) saqlaydi. Array dan farqli o'laroq, elementlar qo'shni xotira joylarida bo'lmasligi mumkin.

## Asosiy Kontseptsiyalar

### Node (Tugun)
```java
class ListNode {
    int val;
    ListNode next;
    
    ListNode(int val) {
        this.val = val;
        this.next = null;
    }
}
```

### Linked List Turlari:
1. **Singly Linked List**: Har bir node faqat keyingi node ga havola
2. **Doubly Linked List**: Har bir node oldingi va keyingi node ga havola
3. **Circular Linked List**: Oxirgi node birinchi node ga ulanadi

## Asosiy Operatsiyalar

### Linked List yaratish:
```java
// Node yaratish
ListNode head = new ListNode(1);
head.next = new ListNode(2);
head.next.next = new ListNode(3);
```

### Linked List ni ko'rsatish:
```java
public void printList(ListNode head) {
    ListNode current = head;
    while (current != null) {
        System.out.print(current.val + " -> ");
        current = current.next;
    }
    System.out.println("null");
}
```

## LeetCode Masalalari

### Masala 1: Reverse Linked List (Easy)
**Muammo**: Linked List ni teskari qiling.

**Yechim 1: Iterative**
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode current = head;
        
        while (current != null) {
            ListNode next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        
        return prev;
    }
}
```

**Yechim 2: Recursive**
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        
        ListNode reversed = reverseList(head.next);
        head.next.next = head;
        head.next = null;
        
        return reversed;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1) iterative, O(n) recursive

---

### Masala 2: Merge Two Sorted Lists (Easy)
**Muammo**: Ikkita tartiblangan linked list ni birlashtiring.

```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(0);
        ListNode current = dummy;
        
        while (list1 != null && list2 != null) {
            if (list1.val <= list2.val) {
                current.next = list1;
                list1 = list1.next;
            } else {
                current.next = list2;
                list2 = list2.next;
            }
            current = current.next;
        }
        
        // Qolgan elementlarni qo'shish
        if (list1 != null) {
            current.next = list1;
        }
        if (list2 != null) {
            current.next = list2;
        }
        
        return dummy.next;
    }
}
```

**Murakkablik**: 
- Time: O(n + m)
- Space: O(1)

---

### Masala 3: Linked List Cycle (Easy)
**Muammo**: Linked List da cycle bor-yo'qligini tekshiring.

**Yechim: Floyd's Cycle Detection (Tortoise and Hare)**
```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        if (head == null || head.next == null) {
            return false;
        }
        
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) {
                return true;
            }
        }
        
        return false;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 4: Remove Nth Node From End of List (Medium)
**Muammo**: Oxiridan N-chi node ni olib tashlang.

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        
        ListNode first = dummy;
        ListNode second = dummy;
        
        // First ni n+1 pozitsiyaga ko'chirish
        for (int i = 0; i <= n; i++) {
            first = first.next;
        }
        
        // First va second ni birga harakatlantirish
        while (first != null) {
            first = first.next;
            second = second.next;
        }
        
        // N-chi node ni olib tashlash
        second.next = second.next.next;
        
        return dummy.next;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 5: Add Two Numbers (Medium)
**Muammo**: Ikkita linked list dagi sonlarni qo'shing.

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode current = dummy;
        int carry = 0;
        
        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry;
            
            if (l1 != null) {
                sum += l1.val;
                l1 = l1.next;
            }
            if (l2 != null) {
                sum += l2.val;
                l2 = l2.next;
            }
            
            carry = sum / 10;
            current.next = new ListNode(sum % 10);
            current = current.next;
        }
        
        return dummy.next;
    }
}
```

**Murakkablik**: 
- Time: O(max(n, m))
- Space: O(max(n, m))

---

### Masala 6: Intersection of Two Linked Lists (Easy)
**Muammo**: Ikkita linked list ning kesishish nuqtasini toping.

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode a = headA;
        ListNode b = headB;
        
        while (a != b) {
            a = (a == null) ? headB : a.next;
            b = (b == null) ? headA : b.next;
        }
        
        return a;
    }
}
```

**Murakkablik**: 
- Time: O(n + m)
- Space: O(1)

---

### Masala 7: Reorder List (Medium)
**Muammo**: Linked List ni qayta tartiblang: L0 → L1 → ... → Ln-1 → Ln → L0 → Ln-1 → L1 → ...

```java
class Solution {
    public void reorderList(ListNode head) {
        if (head == null || head.next == null) {
            return;
        }
        
        // 1. List ni ikki qismga bo'lish
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // 2. Ikkinchi qismni teskari qilish
        ListNode second = slow.next;
        slow.next = null;
        second = reverseList(second);
        
        // 3. Ikkala qismni birlashtirish
        ListNode first = head;
        while (second != null) {
            ListNode temp1 = first.next;
            ListNode temp2 = second.next;
            
            first.next = second;
            second.next = temp1;
            
            first = temp1;
            second = temp2;
        }
    }
    
    private ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode current = head;
        
        while (current != null) {
            ListNode next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        
        return prev;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(1)

---

### Masala 8: Copy List with Random Pointer (Medium)
**Muammo**: Random pointer ga ega linked list ni nusxalang.

```java
import java.util.HashMap;

class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) {
            return null;
        }
        
        HashMap<Node, Node> map = new HashMap<>();
        Node current = head;
        
        // Barcha node larni yaratish
        while (current != null) {
            map.put(current, new Node(current.val));
            current = current.next;
        }
        
        // Pointer larni ulash
        current = head;
        while (current != null) {
            map.get(current).next = map.get(current.next);
            map.get(current).random = map.get(current.random);
            current = current.next;
        }
        
        return map.get(head);
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 9: Reverse Nodes in k-Group (Hard)
**Muammo**: Har K ta node guruhini teskari qiling.

```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        // K ta node bor-yo'qligini tekshirish
        ListNode current = head;
        int count = 0;
        
        while (current != null && count < k) {
            current = current.next;
            count++;
        }
        
        if (count == k) {
            // Keyingi guruhni rekursiv ravishda teskari qilish
            current = reverseKGroup(current, k);
            
            // Joriy guruhni teskari qilish
            while (count > 0) {
                ListNode next = head.next;
                head.next = current;
                current = head;
                head = next;
                count--;
            }
            head = current;
        }
        
        return head;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n/k) - rekursiya stack

---

## Linked List Pattern'lari

### Pattern 1: Two Pointers (Fast & Slow)
```java
ListNode slow = head;
ListNode fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
```

### Pattern 2: Dummy Node
```java
ListNode dummy = new ListNode(0);
dummy.next = head;
ListNode current = dummy;
// ... operations
return dummy.next;
```

### Pattern 3: Reverse Linked List
```java
ListNode prev = null;
ListNode current = head;
while (current != null) {
    ListNode next = current.next;
    current.next = prev;
    prev = current;
    current = next;
}
```

## Amaliy Maslahatlar

1. **Dummy Node**: Bosh node bilan ishlashni osonlashtiradi
2. **Two Pointers**: Cycle detection, middle element topish
3. **Edge Cases**: Null pointer, bitta element, bo'sh list
4. **Memory**: Pointer larni to'g'ri yangilash

## Qo'shimcha Masalalar

- Palindrome Linked List (Easy)
- Remove Duplicates from Sorted List (Easy)
- Swap Nodes in Pairs (Medium)
- Rotate List (Medium)
- Partition List (Medium)
- LRU Cache (Medium)

