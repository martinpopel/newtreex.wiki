## Overview
               | perlA | Java    | utreex    |
---------------|-------|---------|-----------|
accessors      | set   | set,get | properties
method_names   | e     | get     | e
empty_result   | undef | Optional| None
root           | method| method  | method
ordered_default| yes   | no      | yes
descendants    | array | List    | list

### accessors
* **set,get** (Java): `f = node.getForm()`, `node.setForm("hi")`
* **set** (Perl, semiaffordance): `$f = $node->form`, `$node->set_form('hi')`
* **properties** (Python): `f = node.form`, `node.form = "hi"`

### root
This is mainly Python question. In Java, we have `n.getRoot()` (although `public final Node root` would be also possible because the root is not likely to change). In Perl, `n->root` or `n->root()`, both interpreted as a method. In Python, we can have either a **method** `n.root()` where the brackets are obligatory, or a **property** `n.root`, which could be either precomputed and stored in dict, or implemented using `@property` getter function. Utreex currently uses **method**. If the user writes `r = node.root`, it does not work, but may remain unnoticed.

Similarly, `depth`, `next_node` and `prev_node` may be also interpreted as properties but all the current implementations interpret them as methods.

### method_names
* **e**: no special prefix: `descendants()`, `children()`,...
* **get** (Java): `getDescendants()`, `getChildren()`, ...

### empty_results
Methods `parent`, `next_node`, `prev_node` (and possibly others, e.g. `descendants({first_only=>1})`) usually return one node, but may return no node occasionally.
* **undef**, **None** are Perl resp. Python standard means for representing no value
* **Optional** is Java8 way of getting rid of NullPointer exceptions
* **null** C / C++ / Java 7 or older 

### ordered_default
In most implementations it is slower to return descendants sorted according to their `ord`, so there may be two implementations: faster+unordered and slower+ordered. The question is what should be the default one (with shorter name and no parameters).
* **yes**: `descendants()` returns ordered nodes. In utreex the faster+unordered is called `_unordered_descendants_using_children`, in perlA it is called `_descendantsF`.
* **no**: In Java, there are `getDescendants()` and `getOrderedDescendants()`. In old Treex, there is `get_descendants({ordered=>1})`.

TODO: In Java and perlA, there is no method for ordered children and siblings yet!

### descendants
What is the return value of method `descendants` (and children and siblings)?
* **array**, **list**: Perl/Python (growable, dynamic) arrays. The array is a "copy", so it can be modified without affecting the original tree and vice versa (if the original tree is modified, the array stays the same).
* **List** Java interface `List<Node>` does not specify the implementation, but the default implementation uses `ArrayList`. So `getDescendats` returns a copy, but `getChildren` returns the original "live" data structure. 
* **immutable array**
* **live iterator**
* **copy iterator**
