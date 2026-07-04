# Week 1 Notes

---

## Git

### stash

- **git stash** → you change something but don't want to commit yet.

とりあえず 引き出しにしまっておいて、あとで また出して作業する事ができる。

- **git stash pop** — これで戻す。戻した後は stash は消える
- **git stash apply** → これで戻した後も残しておける

### diff

- **git diff** → what changed

### branch + upstream workflow

```
clone from GitHub
   ↓
checkout main
   ↓
checkout feature branch
   ↓
write your code
   ↓
commit your code
   ↓
push your feature branch to your GitHub
   ↓
open a pull request
   ↓
(land) ⇒ merge the pull request into main   ← "landing code"
   ↓
pull main from origin
   ↓
Now all my code is in main
```

- **git push origin -u `<branch>`**
  - `-u` → connect upstream (GitHub) branch to my local branch
  - set the upstream — local branch is now linked to its GitHub counterpart
- **git branch -r** → GitHub remote branches

### PR: squash and merge

- after push → copy the link → paste it in → **must select your own repository**
- `[create pull request]` → `[Squash and merge]` → `[confirm squash and merge]`
必ず自分のをえらぶ!　なぜかクラス皆のレポがオープンになっている。

Finding branches:
- GitHub: `<> code` → `[main]` ⇒ **View all branches** (bottom of list)

### fork model

**Open-source workflow:**
- upstream repo —fork→ your GitHub copy —clone→ your machine
- modify → push back to your fork → **PR back to upstream**

**Class workflow:**
- upstream repo —fork→ your GitHub —clone→ your machine → modify → push
- **PR against your own repository** (not upstream)

---

## Java

### assertEquals (Unit Test)

- **assertEquals** → "it has to be this."
- assertとは、こうでないといけないという意味で、期待値を設定する仕組みになっている

### static vs. instance

インスタンス = クッキー
家の設計図は一枚だけ = static
その設計図から建てた家は何軒もあって、それぞれ別の住所や住人を持っている = インスタンス

- クッキーが焼かれていないのに最初に呼ぶことができる。だからクッキー型に属する static でなければいけない。
- static にすると、クラスの外からアクセスする時に `new Class()` をしなくてもよい → e.g. `Class.PI`

### symbolic constants

- `public static final int SHAPE_TYPE = 0`
- クッキー型に直接書かれている small int
- 変更できない共通の値（定数）3.14 とか
- 大文字

| SHAPE_TYPE | SHAPE_WIDTH | SHAPE_HEIGHT |
|------------|-------------|--------------|
| [0]        | [1]         | [2]          |

`PARAMETER_COUNT = 3` — "expected", "cannot change a static"

### hashCode

- should be **unique**, and must be the **same for equal objects**
- Sketch: a 3×5 rectangle ≠ a 5×3 rectangle
- **So:** `31 × 3 + 5 ≠ 31 × 5 + 3` ✓
  - but `3 + 5 = 5 + 3` ✗ *(plain addition would wrongly make them collide — that's why the multiplier 31 matters)*

### equals()

- **Generate equals() and hashCode()** — IntelliJ Default
  - ⊙ instanceof expression
  - ☑ use getters when available
- `public final boolean equals(Object o)`
- We **cannot compare the contents** with `==` ⇒ it compares memory addresses, not values
  - **primitive** → the value itself
  - **Object** (like Rectangle) → the memory address holds a **pointer** to the data

#### instanceof pattern

- `if (!(o instanceof Rectangle rectangle)) return false;`
  - `(Object o)` — some other object coming in
  - `Rectangle` — class; `rectangle` — local variable
  - if **not** the same type → `return false`
  - if it **is** the same → pattern variable `rectangle` of type `Rectangle` is created

---

## File I/O

- `File file = new File(filename)` — an object that **represents a file path** (not the file contents)
- `List<Shape> shapes = shapesFromFile(filename)` — filename can be relative or a full path
- `Scanner(System.in)` … **File object**
- IntelliJ: Right-click → New → File
- `demo.csv` example:
  - `triangle,6,7`
  - `null` は empty line