# Stack va Queue

## Kirish

Stack va Queue - bu asosiy ma'lumotlar tuzilmalari bo'lib, elementlarni ma'lum tartibda saqlash va olish imkonini beradi.

## Stack (Stek)

Stack - LIFO (Last In First Out) printsipiga asoslangan. Oxirgi kirgan element birinchi chiqadi.

### Asosiy operatsiyalar:
- **push()**: Element qo'shish
- **pop()**: Element olib tashlash
- **peek()**: Eng yuqori elementni ko'rish (olib tashlamasdan)
- **isEmpty()**: Bo'sh ekanligini tekshirish

### Java'da Stack:

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();

stack.push(1);  // [1]
stack.push(2);  // [1, 2]
stack.push(3);  // [1, 2, 3]

int top = stack.peek();  // 3
int popped = stack.pop(); // 3, stack: [1, 2]
```

### ArrayDeque (Stack uchun tavsiya etiladi):

```java
import java.util.ArrayDeque;

ArrayDeque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.pop();
stack.peek();
```

## Queue (Navbat)

Queue - FIFO (First In First Out) printsipiga asoslangan. Birinchi kirgan element birinchi chiqadi.

### Asosiy operatsiyalar:
- **offer() / add()**: Element qo'shish
- **poll() / remove()**: Element olib tashlash
- **peek()**: Birinchi elementni ko'rish
- **isEmpty()**: Bo'sh ekanligini tekshirish

### Java'da Queue:

```java
import java.util.Queue;
import java.util.LinkedList;

Queue<Integer> queue = new LinkedList<>();

queue.offer(1);  // [1]
queue.offer(2);  // [1, 2]
queue.offer(3);  // [1, 2, 3]

int front = queue.peek();  // 1
int removed = queue.poll(); // 1, queue: [2, 3]
```

## LeetCode Masalalari

### Masala 1: Valid Parentheses (Easy)
**Muammo**: Qavslar to'g'ri yopilgan-yopilmaganini tekshiring.

```java
import java.util.Stack;

class Solution {
    public boolean isValid(String s) {
        Stack<Character> stack = new Stack<>();
        
        for (char c : s.toCharArray()) {
            if (c == '(' || c == '[' || c == '{') {
                stack.push(c);
            } else {
                if (stack.isEmpty()) {
                    return false;
                }
                
                char top = stack.pop();
                if ((c == ')' && top != '(') ||
                    (c == ']' && top != '[') ||
                    (c == '}' && top != '{')) {
                    return false;
                }
            }
        }
        
        return stack.isEmpty();
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 2: Min Stack (Medium)
**Muammo**: O(1) vaqtda minimum elementni topadigan stack yarating.

```java
import java.util.Stack;

class MinStack {
    private Stack<Integer> stack;
    private Stack<Integer> minStack;
    
    public MinStack() {
        stack = new Stack<>();
        minStack = new Stack<>();
    }
    
    public void push(int val) {
        stack.push(val);
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val);
        }
    }
    
    public void pop() {
        if (stack.pop().equals(minStack.peek())) {
            minStack.pop();
        }
    }
    
    public int top() {
        return stack.peek();
    }
    
    public int getMin() {
        return minStack.peek();
    }
}
```

**Murakkablik**: 
- Time: O(1) barcha operatsiyalar uchun
- Space: O(n)

---

### Masala 3: Daily Temperatures (Medium)
**Muammo**: Har bir kun uchun keyingi issiqroq kunni toping.

```java
import java.util.Stack;

class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] result = new int[temperatures.length];
        Stack<Integer> stack = new Stack<>();
        
        for (int i = 0; i < temperatures.length; i++) {
            while (!stack.isEmpty() && 
                   temperatures[i] > temperatures[stack.peek()]) {
                int prevIndex = stack.pop();
                result[prevIndex] = i - prevIndex;
            }
            stack.push(i);
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 4: Largest Rectangle in Histogram (Hard)
**Muammo**: Histogramda eng katta to'rtburchak maydonini toping.

```java
import java.util.Stack;

class Solution {
    public int largestRectangleArea(int[] heights) {
        Stack<Integer> stack = new Stack<>();
        int maxArea = 0;
        
        for (int i = 0; i <= heights.length; i++) {
            int h = (i == heights.length) ? 0 : heights[i];
            
            while (!stack.isEmpty() && heights[stack.peek()] > h) {
                int height = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, height * width);
            }
            
            stack.push(i);
        }
        
        return maxArea;
    }
}
```

**Murakkablik**: 
- Time: O(n)
- Space: O(n)

---

### Masala 5: Implement Queue using Stacks (Easy)
**Muammo**: Stack yordamida Queue yarating.

```java
import java.util.Stack;

class MyQueue {
    private Stack<Integer> input;
    private Stack<Integer> output;
    
    public MyQueue() {
        input = new Stack<>();
        output = new Stack<>();
    }
    
    public void push(int x) {
        input.push(x);
    }
    
    public int pop() {
        peek(); // output ni to'ldirish
        return output.pop();
    }
    
    public int peek() {
        if (output.isEmpty()) {
            while (!input.isEmpty()) {
                output.push(input.pop());
            }
        }
        return output.peek();
    }
    
    public boolean empty() {
        return input.isEmpty() && output.isEmpty();
    }
}
```

**Murakkablik**: 
- Time: O(1) amortized
- Space: O(n)

---

### Masala 6: Implement Stack using Queues (Easy)
**Muammo**: Queue yordamida Stack yarating.

```java
import java.util.Queue;
import java.util.LinkedList;

class MyStack {
    private Queue<Integer> queue;
    
    public MyStack() {
        queue = new LinkedList<>();
    }
    
    public void push(int x) {
        queue.offer(x);
        // Yangi elementni boshiga ko'chirish
        for (int i = 0; i < queue.size() - 1; i++) {
            queue.offer(queue.poll());
        }
    }
    
    public int pop() {
        return queue.poll();
    }
    
    public int top() {
        return queue.peek();
    }
    
    public boolean empty() {
        return queue.isEmpty();
    }
}
```

**Murakkablik**: 
- Time: O(n) push uchun, O(1) boshqalar uchun
- Space: O(n)

---

### Masala 7: Next Greater Element I (Easy)
**Muammo**: nums1 dagi har bir element uchun nums2 da keyingi katta elementni toping.

```java
import java.util.*;

class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> nextGreater = new HashMap<>();
        Stack<Integer> stack = new Stack<>();
        
        // nums2 uchun keyingi katta elementlarni topish
        for (int num : nums2) {
            while (!stack.isEmpty() && stack.peek() < num) {
                nextGreater.put(stack.pop(), num);
            }
            stack.push(num);
        }
        
        // nums1 uchun javoblar
        int[] result = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            result[i] = nextGreater.getOrDefault(nums1[i], -1);
        }
        
        return result;
    }
}
```

**Murakkablik**: 
- Time: O(n + m)
- Space: O(n + m)

---

### Masala 8: Design Circular Queue (Medium)
**Muammo**: Circular Queue yarating.

```java
class MyCircularQueue {
    private int[] queue;
    private int front;
    private int rear;
    private int size;
    private int capacity;
    
    public MyCircularQueue(int k) {
        capacity = k;
        queue = new int[k];
        front = 0;
        rear = -1;
        size = 0;
    }
    
    public boolean enQueue(int value) {
        if (isFull()) {
            return false;
        }
        rear = (rear + 1) % capacity;
        queue[rear] = value;
        size++;
        return true;
    }
    
    public boolean deQueue() {
        if (isEmpty()) {
            return false;
        }
        front = (front + 1) % capacity;
        size--;
        return true;
    }
    
    public int Front() {
        return isEmpty() ? -1 : queue[front];
    }
    
    public int Rear() {
        return isEmpty() ? -1 : queue[rear];
    }
    
    public boolean isEmpty() {
        return size == 0;
    }
    
    public boolean isFull() {
        return size == capacity;
    }
}
```

**Murakkablik**: 
- Time: O(1) barcha operatsiyalar uchun
- Space: O(n)

---

## Stack Pattern'lari

### Pattern 1: Monotonic Stack
```java
Stack<Integer> stack = new Stack<>();
for (int num : nums) {
    while (!stack.isEmpty() && condition) {
        stack.pop();
    }
    stack.push(num);
}
```

### Pattern 2: Parentheses Matching
```java
Stack<Character> stack = new Stack<>();
for (char c : s.toCharArray()) {
    if (isOpen(c)) {
        stack.push(c);
    } else {
        if (stack.isEmpty() || !matches(stack.pop(), c)) {
            return false;
        }
    }
}
```

## Queue Pattern'lari

### Pattern 1: BFS (Breadth-First Search)
```java
Queue<Node> queue = new LinkedList<>();
queue.offer(start);
while (!queue.isEmpty()) {
    Node node = queue.poll();
    // Process node
    // Add neighbors
}
```

### Pattern 2: Sliding Window Maximum
```java
Deque<Integer> deque = new ArrayDeque<>();
for (int i = 0; i < nums.length; i++) {
    // Remove out of window
    while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
        deque.pollFirst();
    }
    // Remove smaller elements
    while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
        deque.pollLast();
    }
    deque.offerLast(i);
}
```

## Amaliy Maslahatlar

1. **ArrayDeque vs Stack**: ArrayDeque Stack dan tezroq
2. **LinkedList vs ArrayDeque**: ArrayDeque Queue uchun yaxshiroq
3. **Monotonic Stack**: Monotonik o'suvchi/kamayuvchi stack
4. **Deque**: Ikkala tomondan operatsiyalar kerak bo'lsa

## Qo'shimcha Masalalar

- Remove All Adjacent Duplicates (Easy)
- Remove K Digits (Medium)
- Basic Calculator (Hard)
- Decode String (Medium)
- Asteroid Collision (Medium)
- Sliding Window Maximum (Hard)

