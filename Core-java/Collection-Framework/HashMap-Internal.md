# Java HashMap — Internal Working

---

# Table of Contents

1. Why HashMap?
2. Internal Structure
3. Hashing & Index Calculation
4. Collisions
5. Example — Names to Ages
6. `put()`, `get()`, `remove()`
7. Resizing & Load Factor
8. Java 8 Optimization — Treeification
9. `equals()` & `hashCode()` Contract
10. Simplified HashMap Implementation
11. Thread Safety & Related Maps
12. Quick Revision Summary
13. Interview Questions

---

# 1. Why HashMap?

A `HashMap` stores **key-value pairs** and supports fast operations:

| Operation | Average Time |
|-----------|-------------|
| Insert (`put`) | **O(1)** |
| Search (`get`) | **O(1)** |
| Delete (`remove`) | **O(1)** |

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Sham", 25);
ages.put("Naman", 30);
System.out.println(ages.get("Sham"));    // 25
```

---

# 2. Internal Structure

A HashMap is an **array of buckets**. Each bucket holds a **linked list** of nodes.

```text
Index   Bucket
  0   → null
  1   → null
  2   → [Sham|25] → [Push|22] → null
  3   → null
  ...
  7   → [Naman|30] → null
  ...
 15   → null
```

- Default capacity: **16** buckets
- Each entry is a `Node` holding the key, value, hash, and a pointer to the next node

```java
static class Node<K, V> {
    final int hash;
    final K key;
    V value;
    Node<K, V> next;
}
```

---

# 3. Hashing & Index Calculation

When you call `put(key, value)`, the HashMap must decide **which bucket** to use.

```text
key → hashCode() → hash() spreading → index
```

## Step 1: `hashCode()`

Every object has one:

```java
"Sham".hashCode();    // some int
```

## Step 2: Spread the Bits

```java
static int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

XOR-ing the high 16 bits into the low bits reduces collisions when only low bits are used for the index.

## Step 3: Compute the Index

```java
index = (n - 1) & hash;       // n = table length (always a power of 2)
```

For `n = 16`: `index = hash & 15`, the same as `hash % 16` but faster, always in range 0 to 15.

## Null Keys

`HashMap` allows **one null key** (hash 0, bucket 0) and many null values.

---

# 4. Collisions

A **collision** happens when **different keys map to the same bucket**.

```text
"Sham"  → index 2
"Push"  → index 2   ← collision
```

Resolution: **chaining**. Nodes in the same bucket form a linked list.

```text
Bucket 2:  [Sham|25] → [Push|22]
```

Searching that bucket means walking the chain and comparing keys with `equals()`.

---

# 5. Example — Names to Ages

The indexes below are illustrative for explaining the idea.

```java
ages.put("Sham", 25);     // → index 2
ages.put("Naman", 30);    // → index 7
ages.put("Push", 22);     // → index 2 (collision)
```

```text
Index 2:  [Sham | 25] → [Push | 22]
Index 7:  [Naman | 30]
```

## Re-inserting an Existing Key

```java
ages.put("Sham", 28);     // same key
```

```text
Index 2:  [Sham | 28] → [Push | 22]
          (value replaced, no new node)
```

---

# 6. `put()`, `get()`, `remove()`

## `put(key, value)`

```text
1. hash(key) → index
2. Bucket empty?
      Yes → place a new Node there. Done.
      No  → walk the chain (or tree):
              hash equal AND (key == k OR key.equals(k))?
                 Yes → replace the value. Done.
              Reached the end?
                 → append a new Node at the tail.
3. size++ ; if size > threshold → resize
```

## `get(key)`

```text
1. hash(key) → index
2. Walk the nodes at that bucket
3. Key match (via equals) → return value
4. No match → return null
```

## `remove(key)`

```text
1. hash(key) → index
2. Find the node holding the key
3. Fix the pointers to unlink it:
      first node  → bucket = node.next
      otherwise   → prev.next = node.next
4. size--
```

```text
Before:  [A] → [B] → [C]
remove B
After:   [A] → [C]
```

## Why O(1) on Average?

The hash jumps **straight to a bucket**. With a good hash and a controlled load factor, chains stay very short, so the walk is a few comparisons.

---

# 7. Resizing & Load Factor

| Term | Default | Meaning |
|------|---------|---------|
| **Capacity** | 16 | Number of buckets |
| **Load factor** | 0.75 | How full the table may get before growing |
| **Threshold** | 12 | `capacity × load factor` |

```text
size > threshold  →  resize
```

## Resize Process

```text
1. New table = 2 × old capacity (16 → 32)
2. Every entry is re-bucketed using the new table size (rehash)
3. New threshold = 24
```

Resizing is **O(n)**, but it's rare, so inserts stay O(1) **amortized**.

## Tuning

If you know you'll store ~1000 entries, size it up front to avoid repeated resizing:

```java
Map<String, Integer> map = new HashMap<>(2048);     // or HashMap.newHashMap(1000) in Java 19+
```

---

# 8. Java 8 Optimization — Treeification

Before Java 8, a long chain meant **O(n)** lookups in that bucket (and a bad hash function or malicious keys could make it slow).

Java 8 converts long chains to a **balanced tree (Red-Black Tree)**:

```text
Chain length ≥ 8  AND  table capacity ≥ 64  →  chain becomes a tree
```

| | Linked List | Red-Black Tree |
|--|------------|----------------|
| Search in bucket | O(n) | **O(log n)** |

```text
If the table is smaller than 64 → HashMap resizes instead of treeifying.
When a tree shrinks to 6 nodes or fewer → it converts back to a list.
```

Worst-case lookup improves from O(n) to **O(log n)**.

---

# 9. `equals()` & `hashCode()` Contract

HashMap uses **both**:

- `hashCode()` → **find the bucket**
- `equals()` → **find the exact key** within the bucket

## The Contract

```text
If a.equals(b) is true, then a.hashCode() MUST equal b.hashCode().
```

## Broken Key Example

```java
class Person {
    String name;
    Person(String name) { this.name = name; }
    // equals/hashCode NOT overridden
}

Map<Person, Integer> map = new HashMap<>();
map.put(new Person("Sham"), 25);
map.get(new Person("Sham"));        // null ❌ different identity hash → different bucket
```

## Correct Key

```java
class Person {
    private final String name;

    Person(String name) { this.name = name; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person)) return false;
        return Objects.equals(name, ((Person) o).name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name);
    }
}

map.put(new Person("Sham"), 25);
map.get(new Person("Sham"));        // 25 ✓
```

## Best Practices for Keys

- Override **both** `equals()` and `hashCode()`
- Use **immutable** keys (`String`, `Integer`, records). If a key's fields change after insertion, its hash changes and the entry becomes unreachable

---

# 10. Simplified HashMap Implementation

An array of linked lists with `put`, `get`, and `remove` (no resizing or treeification).

```java
import java.util.Objects;

class MyHashMap<K, V> {

    private static class Node<K, V> {
        final K key;
        V value;
        Node<K, V> next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private static final int CAPACITY = 16;
    private final Node<K, V>[] table;

    @SuppressWarnings("unchecked")
    public MyHashMap() {
        table = (Node<K, V>[]) new Node[CAPACITY];
    }

    private int indexFor(K key) {
        int h = (key == null) ? 0 : key.hashCode();
        h = h ^ (h >>> 16);
        return h & (CAPACITY - 1);
    }

    public void put(K key, V value) {
        int index = indexFor(key);
        Node<K, V> current = table[index];

        if (current == null) {                       // empty bucket
            table[index] = new Node<>(key, value);
            return;
        }

        Node<K, V> prev = null;
        while (current != null) {
            if (Objects.equals(current.key, key)) {  // same key → update
                current.value = value;
                return;
            }
            prev = current;
            current = current.next;
        }
        prev.next = new Node<>(key, value);          // append to the chain
    }

    public V get(K key) {
        Node<K, V> current = table[indexFor(key)];
        while (current != null) {
            if (Objects.equals(current.key, key)) {
                return current.value;
            }
            current = current.next;
        }
        return null;
    }

    public V remove(K key) {
        int index = indexFor(key);
        Node<K, V> current = table[index];
        Node<K, V> prev = null;

        while (current != null) {
            if (Objects.equals(current.key, key)) {
                if (prev == null) {
                    table[index] = current.next;     // removing the first node
                } else {
                    prev.next = current.next;        // unlink from the middle/end
                }
                return current.value;
            }
            prev = current;
            current = current.next;
        }
        return null;
    }
}
```

```java
MyHashMap<String, Integer> map = new MyHashMap<>();
map.put("Sham", 25);
map.put("Naman", 30);
map.put("Sham", 28);                 // updates existing key

System.out.println(map.get("Sham"));  // 28
map.remove("Naman");
System.out.println(map.get("Naman")); // null
```

---

# 11. Thread Safety & Related Maps

`HashMap` is **not thread-safe**. Concurrent modification can corrupt data or throw `ConcurrentModificationException` during iteration.

| Map | Ordering | Thread-safe | Notes |
|-----|----------|-------------|-------|
| `HashMap` | None | ✗ | Fastest general-purpose map |
| `LinkedHashMap` | Insertion order | ✗ | HashMap + linked list of entries |
| `TreeMap` | Sorted by key | ✗ | Red-Black Tree, O(log n) |
| `Hashtable` | None | ✓ (fully synchronized) | Legacy, slow, no null keys/values |
| `ConcurrentHashMap` | None | ✓ | Preferred for concurrency |
| `Collections.synchronizedMap(m)` | Same as wrapped | ✓ | Wrapper, locks the whole map |

---

# 12. Quick Revision Summary

```text
Structure     → array of buckets (default 16), each a linked list (or tree)
Index         → (n - 1) & hash(key)
Collision     → chaining in the same bucket
put           → hash → bucket → empty? new Node : walk chain, equals() match? update : append
get           → hash → bucket → walk chain comparing with equals()
remove        → find node, re-link pointers
Load factor   → 0.75; resize (×2) when size > threshold (12 for 16)
Java 8        → chain ≥ 8 (and capacity ≥ 64) → Red-Black Tree → O(log n)
Contract      → equal objects must have equal hashCodes
```

| Case | Time |
|------|------|
| Average | O(1) |
| Worst, before Java 8 | O(n) |
| Worst, Java 8+ (tree) | O(log n) |

---

# 13. Interview Questions

## Q1

How does a HashMap work internally?

**Answer:**

It's an array of buckets. The key's hash decides the bucket index. Entries in the same bucket are chained in a linked list (or a tree for long chains). `equals()` finds the exact key inside the bucket.

---

## Q2

What is the default capacity and load factor?

**Answer:**

Capacity 16 and load factor 0.75, giving a resize threshold of 12.

---

## Q3

What is a hash collision and how is it handled?

**Answer:**

When different keys map to the same bucket. HashMap handles it by chaining the nodes in a linked list at that bucket (converted to a tree when long).

---

## Q4

How does `put()` work?

**Answer:**

Hash the key to get the index. If the bucket is empty, add a node. Otherwise walk the chain: if a key matches via `equals()`, replace its value; if not, append a new node. Resize if size exceeds the threshold.

---

## Q5

What happens when you put an existing key again?

**Answer:**

The existing node's value is replaced. No new node is created.

---

## Q6

How does `get()` work?

**Answer:**

Hash the key, go to the bucket, and walk its nodes comparing keys with `equals()`. Return the matching value or `null`.

---

## Q7

Why is HashMap lookup O(1)?

**Answer:**

The hash maps the key directly to a bucket, and with a good hash function and load-factor control the chain in that bucket is very short.

---

## Q8

What changed in Java 8 for HashMap?

**Answer:**

Long chains (8+ nodes, with capacity ≥ 64) are converted into balanced Red-Black Trees, improving worst-case bucket search from O(n) to O(log n).

---

## Q9

Why must you override both `equals()` and `hashCode()` for custom keys?

**Answer:**

`hashCode()` selects the bucket and `equals()` identifies the key within it. If equal objects have different hash codes, lookups look in the wrong bucket and fail.

---

## Q10

Why should HashMap keys be immutable?

**Answer:**

If a key's fields change after insertion, its hash changes, so the entry sits in the wrong bucket and can no longer be found.

---

## Q11

What triggers a resize and what happens?

**Answer:**

When size exceeds capacity × load factor. The table doubles in size and all entries are rehashed into the new buckets.

---

## Q12

Does HashMap allow null keys and values?

**Answer:**

Yes: one null key (stored in bucket 0) and any number of null values. `Hashtable` and `ConcurrentHashMap` allow neither.

---

## Q13

Is HashMap thread-safe? What should you use instead?

**Answer:**

No. Use `ConcurrentHashMap` for concurrent access, or wrap with `Collections.synchronizedMap()`.

---

## Q14

Why is the table size always a power of 2?

**Answer:**

It lets the index be computed with a fast bitwise AND, `(n - 1) & hash`, equivalent to modulo, and keeps resizing simple because each entry either stays in place or moves by exactly the old capacity.
