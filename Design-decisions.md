## API issues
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
* **Optional** is a Java 8 way of getting rid of NullPointer exceptions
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

## Implementation issues
               | perlA         | Java        | utreex      | Treex
---------------|---------------|-------------|-------------|-----------|
object         | array         | compiled    | slots       | hash
children       | linkedL       | array       | sorted-array| bi-linkedL
all-descendants| sorted-array  | no          | sorted-array| no
descendants    | via-children  | via-children| via-children| via-children
root           | stored        | stored      | computed    | computed

### object
Data structure of the Node objects.
* **array**: Perl array-based objects (`bless [@fields], $class`)
* **slots**: Python `__slots__`, similar to Perl array-based objects
* **hash**, **dict**: Perl/Python hash-table-based objects, any attributes possible
* **compiled**: Java standard

### children
How is the sequence of children of a given node represented?
* **array**: `ArrayList` in Java, `list` in Python, not sorted by `ord`
* **sorted-array**: kept sorted by `ord`
* **linkedL**: linked list, each node has pointers (or references) `first_child` and `next_sibling`
* **bi-linkedL**: doubly-linked list, each node has in addition pointers `last_child` and `prev_sibling`

### all-descendants
Iterating though all nodes of a given tree is a very frequent task, which can be optimized.
* **sorted-array**: root keeps an array of all nodes sorted by `ord`
* **sorted-linkedL**: each node (including root) has a `next_node` pointer
* **no**: all-descendants are not precomputed, but obtained via children and sorted (unless unsorted asked)

### descendants
How is method `descendants()` implemented if called on a non-root node?
* **via-children**: depth-in traversal via children, sorted (unless unsorted asked)
* **via-all-descendants**: each node has pointers (or ord numbers) `first_desc` and `last_desc` and also a list of "exception-ancestors" for handling non-projectivities (not implemented yet)

### root
* **stored**: each node has a direct pointer to the root node (or, in Java, to the Tree object which stores the root)
* **computed**: following the `parent` pointers
