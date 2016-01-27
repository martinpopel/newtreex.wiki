## API issues
               | PerlA  | Java      | Utreex    |
---------------|--------|-----------|-----------|
accessors      | set    | set,get   | properties
method_names   | e      | get       | e
method_params  | hashref| positional| named/positional
empty_result   | undef  | Optional  | None
root           | method | method    | method
ord_setter     | no     | yes       | yes
ord_contract   | strict | strict-u  | strict?-u
new_child_ord  | last   | -1        | ?
ordered_default| yes    | no        | yes
descendants    | array  | List      | list

### accessors
* **set,get** (Java): `f = node.getForm()`, `node.setForm("hi")`
* **set** (Perl, semiaffordance): `$f = $node->form`, `$node->set_form('hi')`
* **properties** (Python): `f = node.form`, `node.form = "hi"`

### method_names
* **e**: no special prefix: `descendants()`, `children()`,...
* **get** (Java): `getDescendants()`, `getChildren()`, ...
This is related to the question of accessors - whether the methods have similar names. Note that `children()`, `descendants()` and `siblings()` can have parameters, so it would not be wise to treat them as properties in Python.

### method_params
It is useful to have optional named parameters with default values for some methods.
Most of these params are booleans (shift* `without_children`, descendants/children/siblings `following_only`, `preceding_only`, `add_self`) but also Node (`descendants(except=node)`).
* Python offers fast **named/positional** parameters with default values, which is an ideal situation. Parameter validation is not considered Pythonic, but there are decorators if needed.
* Perl has positional params and it is usual to use **hashref** for the optional named params. Creating a hashref has a tiny overhead (but validation of the hashref has a relatively big overhead, there are many modules for this, e.g. Kavorka or Method::Signatures). Instead of hashref (`descendants({following_only=>1, add_self=>1})`), one could use also **hash** (`descendants(following_only=>1, add_self=>1)`) or for boolean params **list** (`descendants('following_only', 'add_self')`), which is a bit faster, but non-standard (and needs some boilerplate inside methods).
* Java has **positional** params, with possible **varargs** (`descendants(boolean... listOfBooleanParameters)`). It is also possible to **overload** the method, but this does not allow to have two optional parameters of the same type. Or `Optional<Boolean>`. All these ways do not provide named parameters, so the readability of the code suffers (`descendants(true,false,true)`). One can use **map** (`Map<String, Object> parameters`), but this is probably slower, not so common and it needs a boilerplate for parameter extraction and validation.

### empty_results
Methods `parent`, `next_node`, `prev_node` (and possibly others, e.g. `descendants({first_only=>1})`) usually return one node, but may return no node occasionally.
* **undef**, **None** are Perl resp. Python standard means for representing no value
* **Optional** is a Java 8 way of getting rid of NullPointer exceptions
* **null** C / C++ / Java 7 or older 

### root
This is mainly Python question. In Java, we have `n.getRoot()` (although `public final Node root` would be also possible because the root is not likely to change). In Perl, `n->root` or `n->root()`, both interpreted as a method. In Python, we can have either a **method** `n.root()` where the brackets are obligatory, or a **property** `n.root`, which could be either precomputed and stored in dict, or implemented using `@property` getter function. Utreex currently uses **method**. If the user writes `r = node.root`, it does not work, but may remain unnoticed.

Similarly, `depth`, `next_node` and `prev_node` may be also interpreted as properties, but all the current implementations interpret them as methods.

### ord_setter
Nodes should have method/property `ord`, which returns an integer (position in the surface order).
An implementation question is whether this value is kept stored in the nodes, or if it is computed on-the-fly.
First API question is whether the users are allowed/expected to change `ord` directly? In other words, is there a public setter?
* **yes**: in Java, there is `public void setOrd(int ord)`, in Utreex you can do `node.ord = 5`
* **no**: in PerlA, there is no public setter (internally, `$node->[$ORD] = 5` is used), so the users are adviced/forced to use only the `shift_`* methods for changing word order.

### ord_contract
* **strict**: users can rely on all `ord`s being always defined and forming a sequence of integers 1,2,3...number_of_nodes (no gaps, root has ord=0).
* **strict-u**: also no gaps allowed, but some nodes may have undefined ord (see below). I've marked Java and Utreex with this label, although they have public ord setter (see above) without any validation, so the users can actually break anything.
* **gaps**, **gaps-u**: gaps are possible
* **frac**, **frac-u**: fractional (non-integer) ords are possible (gaps are not well defined here, so they are allowed:-)

### new_child_ord
What is the ord of a new node just created with `create_child()`?
(Of course, we could add parameter `create_child(after=another_node)`, but this question asks what is the default.)
* **last** it is added as a last node of the sentence (which is usually fast). This can create non-projectivities. Users are expected to use `shift_`* methods after `create_child()`, but in some cases (building a tree left-to-right) it is not needed.
* In Java, ord has a default value **-1**. In Utreex, I am not sure, maybe **`None`**.
* **last-child**: add the new as the last child of its parent (and also last descendant, i.e. projectively). I think this would be most user-friendly (but slower in some implementations).

### ordered_default
In most implementations it is slower to return descendants sorted according to their `ord`, so there may be two implementations: faster+unordered and slower+ordered. The question is what should be the default one (with shorter name and no parameters).
* **yes**: `descendants()` returns ordered nodes. In Utreex the faster+unordered is called `_unordered_descendants_using_children`, in perlA it is called `_descendantsF`.
* **no**: In Java, there are `getDescendants()` and `getOrderedDescendants()`. In old Treex, there is `get_descendants({ordered=>1})`.

TODO: In Java and PerlA, there is no method for ordered children and siblings yet!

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