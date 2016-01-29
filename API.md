# API design decisions
                                    | PerlA     | Java      | Utreex    |
------------------------------------|-----------|-----------|-----------|
[[accessors|API#accessors]]         | set       | set,get   | properties
[[method_names|API#method_names]]   | e         | get       | e
[[method_params|API#method_params]] | hashref   | positional| named/positional
[[empty_result|API#empty_result]]   | undef     | Optional  | None
[[properties|API#properties]]       | no        | no        | mixed
[[ord_setter|API#ord_setter]]       | no        | yes       | yes
[[ord_contract|API#ord_contract]]   | strict    | strict-u  | strict?-u
[[new_child_ord|API#new_child_ord]] | last      | -1        | ?
[[new_nodes|API#new_nodes]]         | child_only| ?         | ?
[[set_parent|API#set_parent]]       | strict-u  |           |
[[ordered_def|API#ordered_def]]     | yes       | no        | yes
[[descendants|API#descendants]]     | array     | List      | list

### accessors
* **set,get** (Java): `f = node.getForm()`, `node.setForm("hi")`
* **set** (Perl, semiaffordance): `$f = $node->form`, `$node->set_form('hi')`
* **properties** (Python): `f = node.form`, `node.form = "hi"`

### method_names
This is related to the question of accessors - whether the methods should have similar names (with or without the "get" prefix). Note that `children()`, `descendants()` and `siblings()` can have parameters, so it would not be wise to treat them as properties in Python. Other methods have no parameters: `parent`, `root`, `bundle`, `document`, `id`, `depth`, `next_node`, `prev_node`, `address` (filename+id).

* **e**: no special prefix: `descendants()`, `children()`,...
* **get** (Java): `getDescendants()`, `getChildren()`, ...
* **mixed**: some methods have the "get" prefix, some not. But which and why?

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

### properties
This is mainly Python question whether the API should provide `root`, `descendants`, `children` etc. as method or as a property.
* **no**: In Java, we have `n.getRoot()` (although `public final Node root` would be also possible because the root cannot change if we forbid moving a node from between trees). In Perl, both `$n->root` and `$n->root()` are interpreted as a method (but in PerlA it is not possible to do `$n->root = $n` because using Variable::Magic or Sentinel is too slow).
* **mixed**: In Python, we can have either a *method* `n.root()` where the brackets are obligatory, or a *property* `n.root`, which could be either precomputed and stored in dict, or implemented using `@property` getter function. Utreex currently uses *method*. If the user writes `r = node.root`, it does not work, but may remain unnoticed. What is a bit unfortunate is that `descendants()` is a method, but `children` is a property.
Similarly, `depth`, `next_node` and `prev_node` could be also implemented as properties, but currently they are methods.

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

### new_nodes
* **child_only**: The only official way for creating new nodes is the method `$parent->create_child()`, which internally calls the node constructor and attaches the new node to a specified parent (possibly using `set_parent`). A node can never exist without having a parent and root (and being in a bundle and document).
When creating trees (loading from CoNLL-U), it is necessary to attach all nodes first to the root and then re-attach them to the correct parent. This may be (depending on the implementation of `set_parent`) unnecessarily slow because all nodes are first added to the array/linked-list of children of the root and then most of them are deleted from this array/list. Similarly, when re-parsing a tree, all nodes must be attached first to the root and then to the correct parent, in order to prevent (temporary) cycles. (Of course, fast CoNLL-U loading is so important that it can be implemented using non-public methods.)
* **create_node**: There is a method `$root->create_node()`, which creates a node within a sentence/tree, but does not attach it to any parent. So depending on the implementation the node can have stored root (and ord and id), but still it has no parent and it is not included in any array/linked-list of children. Also, it may be allowed to `set_parent(undef)`, i.e. detach a node from its parent (without setting a new parent or deleting the node and its subtree). On one hand, this can speedup the above-mentioned CoNLL-U loading and re-parsing. On the other hand, this adds complexity as nodes can be in more states (attached/detached), root cannot be recognized just as a node without parent, etc.
* **constructor**: Using constructor for creating new nodes is officially allowed. So a node can exist without being member of any sentence/tree/bundle/document. So `set_parent` needs to take care about attaching such newly created nodes (setting their root, id,...).

### set_parent
* **strict**: Attempts to move a node to a different tree using `set_parent` raise an exception. Attempts to create a cycle raise an exception.
* **strict-m**: Moving a node to a different tree using `set_parent` is allowed (and checked it works as expected).
* **strict-u**: Moving a node to a different tree is not allowed, but not checked (so it is the responsibility of the users to not do it).
* **cycles** Cycles are allowed (e.g. to allow "temporary" cycles while re-parsing a tree, or to allow real permanent cycles). In this case, there should be a check that no API methods (e.g. `root` or `depth`) result in infinite cycles.

### ordered_def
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
