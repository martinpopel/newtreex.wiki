## Overview
              | perlA | Java    | utreex    |
--------------|-------|---------|-----------|
accessors     | set   | set,get | properties
method_names  | e     | get     | e
empty_result  | undef | Optional| None
root          | method| method  | method
ordered       |

### accessors
* **set,get** (Java): `f = node.getForm()`, `node.setForm("hi")`
* **set** (Perl, semiaffordance): `$f = $node->form`, `$node->set_form('hi')`
* **properties** (Python): `f = node.form`, `node.form = "hi"`

### root
This is mainly Python question. In Java, we have `n.getRoot()` (although `public final Node root` would be also possible because the root is not likely to change). In Perl, `n->root` or `n->root()`, both interpreted as a method. In Python, we can have either a **method** `n.root()` where the brackets are obligatory, or a **property** `n.root`, which could be either precomputed and stored in dict, or implemented using `@property` getter function. Utreex currently uses **method**. If the user writes `r = node.root`, it does not work, but may remain unnoticed.

Similarly, `depth`, `next_node` and `prev_node` may be also int

### method_names
* **e**: no special prefix: `descendants()`, `children()`,...
* **get** (Java): `getDescendants()`, `getChildren()`, ...

### ordered