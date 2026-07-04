# Week 2 Notes

---

## Memory model

### variables + mutability

name variable はこの番地 — メモリ番地　例えば `0xFFFC`
name という4バイトが メモリのどこにあるか、プログラマは しらなくてもいい。

- Sketch: `123 "Batman"` —change→ `456 "Robin"`

- **String** — immutable
- **Integer** — immutable
  - → copy the address — `original.getName()`
- `List<Integer> numberCopy = new ArrayList<>()`
  - これは mutable なので — `new` で 別にオブジェクトを作る。
  - 別につくることで、変更したときに、元の list に影響しない。
  - copy by pointer ✗
  - `numberCopy.addAll(original.getNumbers())`

### shallow copy vs. deep copy

`MyObject object1 = object` — この場合 → **Shallow copy**

**Shallow (sketch):**
- `object` (new) → `| name (immutable String) | score (immutable Integer) | list (mutable Array) |`
- `object1` ↗ points at the **same** record

 Object1 も同じ所をポイントしているので、object1.list.add(100) すると、object.list も 変わる。

**Deep (sketch):**
- `object` → `| name | score | list |` — object は "Mike", object1 は "Bob"
- `object1` → its **own** `| name | score | list |` ← **new**

 list は Mutable なので、List は 別に new で、for loop を使って コピーする必要がある。

- `object1 = object` → **pointer copy** — shallow copy **by reference**
- `MyObject object1 = MyObject.copy(object)` ⇓
  - **This method contains `new`!!** — reserving a new memory space and copying data → addresses are **different**
- `int x = 0` mutable (primitives can be reassigned)
- **String is immutable** 

---

## Git

### initial commit

```
git checkout -b initial
git commit -m "initial commit"
```

### branching: always specify the base

```
git checkout -b <branch> origin/main
```

 base ブランチ ← 必ず入れる事!!

### syncing local main

```
git checkout main
git pull
```

 これで GitHub の main を コピーできる。

### renaming a branch

```
git branch -m <old-name> <new-name>
```

 これはで名前を変えることができる。元の名前は消える。

### push: always name the branch

```
git push origin -u <branch>
```

この時 "your branch is ahead of 'origin/main'" だから、push だけしてしまうと main に 直接 push してしまうので、必ず ブランチネームを つける事。

### staging a specific file

```
git add src/main/java/Jotto.java     — just this file
```

### stale main scenario
Your **LOCAL** main branch can go stale if you don't pull from GitHub before merging your feature branch.

**Why local main can go stale:**
1. GH: merge `more-unit-tests` → main (GH side)
2. Your **LOCAL** main branch has **OLD** copy of JottoTest
3. You try to checkout **LOCAL** main with **OLD** JottoTest
4. `more_unit_tests` branch has **NEW** JottoTest
5. You updated **ON TOP OF** the new one

Diagram: GitHub `main` ←push— Local feature branch → main ✗ — *because different* (JottoTest versions diverge)

---

## Jotto

### scoring: letter histogram
Use a letter histogram to score a guess against the secret word.
