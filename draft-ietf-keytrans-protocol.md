---
title: "Key Transparency Protocol"
category: std
pi:
  tocDepth: 2

docname: draft-ietf-keytrans-protocol-latest
submissiontype: IETF
v: 3
area: SEC
workgroup: KEYTRANS Working Group
keyword:
  - key transparency
venue:
  group: "Key Transparency"
  type: "Working Group"
  mail: "keytrans@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/keytrans/"
  github: "ietf-wg-keytrans/draft-protocol"
  latest: "https://ietf-wg-keytrans.github.io/draft-protocol/draft-ietf-keytrans-protocol.html"

author:
 -
    fullname: "Brendan McMillion"
    organization: Independent
    email: "brendanmcmillion@gmail.com"
 -
    fullname: "Felix Linker"
    email: "linkerfelix@gmail.com"

normative:
  SHS: DOI.10.6028/NIST.FIPS.180-4
  SEC1:
    target: https://www.secg.org/sec1-v2.pdf
    title: "SEC 1: Elliptic Curve Cryptography, Version 2.0"
    date: 2009-05-21
    author:
      - org: Standards for Efficient Cryptography Group

informative:
  CONIKS:
    target: https://eprint.iacr.org/2014/1004
    title: "CONIKS: Bringing Key Transparency to End Users"
    date: 2014-04-27
    author:
      - name: Marcela S. Melara
      - name: Aaron Blankstein
      - name: Joseph Bonneau
      - name: Edward W. Felten
      - name: Michael J. Freedman
  SEEMLess:
    target: https://eprint.iacr.org/2018/607
    title: "SEEMless: Secure End-to-End Encrypted Messaging with less trust"
    date: 2018-06-18
    author:
      - name: Melissa Chase
      - name: Apoorvaa Deshpande
      - name: Esha Ghosh
      - name: Harjasleen Malvai
  OPTIKS:
    target: https://eprint.iacr.org/2023/1515
    title: "OPTIKS: An Optimized Key Transparency System"
    date: 2023-10-04
    author:
      - name: Julia Len
      - name: Melissa Chase
      - name: Esha Ghosh
      - name: Kim Laine
      - name: Radames Cruz Moreno
  Merkle2:
    target: https://eprint.iacr.org/2021/453
    title: "Merkle^2: A Low-Latency Transparency Log System"
    date: 2021-04-08
    author:
      - name: Yuncong Hu
      - name: Kian Hooshmand
      - name: Harika Kalidhindi
      - name: Seung Jin Yang
      - name: Raluca Ada Popa
  CREDENTIALS:
    target: https://Bren2010.github.io/draft-credentials/draft-mcmillion-keytrans-credentials.html
    title: "Key Transparency Credentials"
    author:
      - name: Brendan McMillion


--- abstract

While there are several established protocols for end-to-end encryption,
relatively little attention has been given to securely distributing the end-user
public keys for such encryption. As a result, these protocols are often still
vulnerable to eavesdropping by active attackers. Key Transparency is a protocol
for distributing sensitive cryptographic information, such as public keys, in a
way that reliably either prevents interference or detects that it occurred in a
timely manner.

--- middle


# Introduction

End-to-end encrypted communication services rely on the secure exchange of
public keys to ensure that messages remain confidential. It is typically assumed
that service providers correctly manage the public keys associated with each
user's account. However, this is not always true. A service provider that is
compromised or malicious can change the public keys associated with a user's
account without their knowledge, thereby allowing the provider to eavesdrop on
and impersonate that user.

This document describes a protocol that enables a group of users to ensure that
they all have the same view of the public keys associated with each other's
accounts. Ensuring a consistent view allows users to detect when unauthorized
public keys have been associated with their account, indicating a potential
compromise.

More detailed information about the protocol participants and the ways the
protocol can be deployed can be found in {{?ARCH=I-D.ietf-keytrans-architecture}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

## Presentation Language

This document uses the presentation language and encoding format defined in
{{Section 2.1 of !RFC9420}} to describe the structure of protocol messages. As
in {{RFC9420}}, the `optional<T>` notation is used to denote an optional value,
and the `<V>` notation is used to denote a variable-length vector whose length
in bytes is encoded as a variable-size integer.

# Tree Construction

A Transparency Log is a verifiable data structure that maps a *label-version
pair* to some unstructured data such as a cryptographic public key. Labels
correspond to user identifiers, and a new version of a label is created each
time the label's associated value changes.

KT uses a *prefix tree* to store a mapping from each label-version pair
to a commitment to the label's value at that version. Every time the prefix
tree changes, its new root hash and the current timestamp are stored in a *log
tree*. The benefit of the prefix tree is that it is easily searchable and the
benefit of the log tree is that it can easily be verified to be append-only. The
data structure powering KT combines a log tree and a prefix tree, and is called
the *combined tree*.

This section describes the operation of prefix trees, log trees, and the
combined tree structure, at a high level. More precise algorithms for computing
the intermediate and root values of the trees are given in
{{cryptographic-computations}}.

## Terminology

Trees consist of *nodes*, which have a byte string as their *value*. A node is
either a *leaf* if it has no children, or a *parent* if it has either a *left
child* or a *right child*. A node is the *root* of a tree if it has no parents,
and an *intermediate* if it has both children and a parent. Nodes are *siblings*
if they share the same parent.

The *descendants* of a node are that node, its children, and the descendants of
its children. A *subtree* of a tree is the tree given by the descendants of a
particular node, called the *head* of the subtree.

The *direct path* of a root node is the empty list, and of any other node is the
concatenation of that node's parent along with the parent's direct path. The
*copath* of a node is the node's sibling concatenated with the list of siblings
of all the nodes in its direct path, excluding the root.

The *size* of a tree or subtree is defined as the number of leaf nodes it
contains.

## Log Tree

Log trees store information in the chronological order that it was added, and
are constructed as *left-balanced* binary trees.

A binary tree is *balanced* if its size is a power of two and for any parent
node in the tree, its left and right subtrees have the same size. A binary tree
is *left-balanced* if for every parent, either the parent is balanced, or the
left subtree of that parent is the largest balanced subtree that could be
constructed from the leaves present in the parent's own subtree. Given a list of
`n` items, there is a unique left-balanced binary tree structure with these
elements as leaves. Note also that every parent always has both a left and right
child.

~~~ aasvg
                             X
                             |
                   .---------+.
                  /            \
                 X              |
                 |              |
             .---+---.          |
            /         \         |
           X           X        |
          / \         / \       |
         /   \       /   \      |
        X     X     X     X     X

Index:  0     1     2     3     4
~~~
{: title="A log tree containing five leaves."}

Log trees initially consist of a single leaf node. New leaves are
added to the right-most edge of the tree along with a single parent node to
construct the left-balanced binary tree with `n+1` leaves.

~~~ aasvg
                             X
                             |
                   .---------+---.
                  /               \
                 X                 |
                 |                 |
             .---+---.             |
            /         \            |
           X           X           X
          / \         / \         / \
         /   \       /   \       /   \
        X     X     X     X     X     X

Index:  0     1     2     3     4     5
~~~
{: title="Example of inserting a new leaf with index 5 into the previously
depicted log tree. Observe that only the nodes on the path from the new root to
the new leaf change."}

Leaves can have arbitrary data as their value, and are frequently referred to as
"log entries" later in the document. The value of a parent node is always the
hash of the combined values of its left and right children.

Log trees are powerful in that they can provide both *inclusion proofs*, which
demonstrate that a leaf is included in a log, and *consistency proofs*, which
demonstrate that a new version of a log is an extension of a previous version.

Inclusion and consistency proofs in KT differ from similar protocols in that
proofs only ever contain the values of nodes that are the head of a balanced
subtree. Whenever the value of the head of a non-balanced subtree is needed by a
verifier, the prover breaks down the non-balanced subtree into the
smallest-possible number of balanced subtrees and provides the value of the head
of each. This allows verifiers to cache a larger number of intermediate values
than would otherwise be possible, reducing the size of subsequent responses.

As a result, an inclusion proof for a leaf is given by providing the copath
values of the leaf with any non-balanced subtrees broken down as mentioned. The
proof is verified by hashing the leaf value together with the copath values,
re-computing the head values of non-balanced subtrees where needed, and checking
that the result equals the root value of the log.

~~~ aasvg
                             X
                             |
                   .---------+---.
                  /               \
                 X                 |
                 |                 |
             .---+---.             |
            /         \            |
          (X)          X          (X)
          / \         / \         / \
         /   \       /   \       /   \
        X     X     X    (X)    X     X

Index:  0     1     2     3     4     5
~~~
{: title="Illustration of an inclusion proof. To verify that leaf 2 is included
in the tree, the prover provides the verifier with the values of leaf 2's
copath. These nodes are marked by (X)."}

When requesting a consistency proof, verifiers are expected to have retained the
head values of the largest-possible balanced subtrees (these will later be
defined as the "full subtrees") of the previous version of the log. A
consistency proof then consists of the minimum set of node values that are
necessary to compute the root value of the new version of the log from the
values that the verifier retained.

~~~ aasvg
                             X
                             |
                   .---------+---------.
                  /                     \
                (X)                      X
                 |                       |
             .---+---.               .---+.
            /         \             /      \
           X           X           X        |
          / \         / \         / \       |
         /   \       /   \       /   \      |
        X     X     X     X    (X)   [X]   [X]

Index:  0     1     2     3     4     5     6
~~~
{: title="Illustration of a consistency proof between a log with 5 and with 7
leaves respectively. The verifier is expected to already have the values (X), so
the prover provides the verifier with the values of the nodes marked [X]. By
combining these, the verifier is able to compute the new root value of the
log."}

## Prefix Tree

Prefix trees are binary search trees that store a mapping between search keys
and their corresponding values, with the ability to efficiently prove that a
search key's value was looked up correctly.

Each leaf node represents a specific mapping from a search key to a value. Each
parent node has exactly two children and a *separator*. A separator is a byte
string that is greater than every search key in the subtree headed by the
parent's left child, and less than or equal to every search key in the subtree
headed by the parent's right child. Search keys and separators are compared as
byte strings, where a byte string that is a proper prefix of another sorts
first.

A prefix tree can be searched by starting at the root node and moving to the
left child if the search key is less than the root's separator, or the right
child otherwise. This is then repeated recursively until the search terminates
at a leaf node, which may or may not be for the desired search key.

~~~ aasvg
                          [c]
                           |
                    .------+------.
                   /               \
                  [b]             [d]
                   |               |
                .--+--.         .--+--.
               /       \       /       \
Search Key:  alice    bob    carol    dave
Value:         A       B       C       D
~~~
{: title="A prefix tree containing four leaves. Separators are shown in
brackets."}

New mappings are added to the tree by searching it according to the same
process. If the tree is empty, the new leaf becomes the root. Otherwise, the
leaf where the search terminates is replaced by a new parent node, whose
children are that leaf and a new leaf for the new key-value pair, ordered by
search key. The Transparency Log may then rebalance the tree.

An existing key-value pair may be removed from the tree by removing the
corresponding leaf node. If the leaf is the root, the tree becomes empty.
Otherwise, the removed leaf's sibling replaces its parent, moving the sibling up
one level in the tree, and the parent's separator is discarded. As with
additions, the Transparency Log may then rebalance the tree.

Rebalancing the tree means rearranging some of its parent nodes, without
changing the leaves or their order, so that leaves are not unnecessarily deep.
The Transparency Log controls the balance of the tree through the separators
that it chooses for each parent node. The Transparency Log is able to choose
separators in any manner it finds appropriate. Other participants do not
restrict its choices as long as specific leaves remain present in the tree and
it remains possible to find them through the search process described above.

In some cipher suites, search keys are chosen in a way that is indistinguishable
from random and unpredictable to outside parties. When using one of these cipher
suites, the Transparency Log MAY leave the tree unbalanced. In this case, the
average leaf will be about 35% deeper than in a perfectly balanced tree, and the
deepest leaf will be approximately twice as deep as the average leaf.

When not using one of these cipher suites, the Transparency Log SHOULD actively
balance the tree to prevent arbitrarily long search paths from being created.
The approach described in {{choosing-separators}} is RECOMMENDED.

~~~ aasvg
                             [c]
                              |
                    .---------+---------.
                   /                     \
                  [b]                   [d]
                   |                     |
                .--+--.             .----+----.
               /       \           /           \
               |       |         [cat]         |
               |       |           |           |
               |       |        .--+--.        |
               |       |       /       \       |
Search Key:  alice    bob    carol    cat     dave
Value:         A       B       C       E       D
~~~
{: title="The previous prefix tree after adding the key-value pair: cat -> E."}

The value of a leaf node is a hash of its key-value pair, while the value of a
parent node is the hash of the combined values of its separator and its left and
right children.

An inclusion proof is given by providing the leaf value, along with the
separator of each parent node and the value of each copath node. A non-inclusion
proof is given by providing an inclusion proof that follows the path for the
intended search key, but ends at a leaf for a different search key. In either
case, the proof is verified by hashing together the leaf with the separators and
copath values and checking that the result equals the root value of the tree.

### Choosing Separators

Each node on a leaf's direct path adds one separator and one copath value to its
inclusion proof. Transparency Logs can keep proofs small by choosing separators
that are short, and by arranging parent nodes such that shorter separators are
generally closer to the root.

If `a` is the greatest search key in a parent node's left subtree and `b` is the
least search key in its right subtree, then the shortest possible separator is
the first `n+1` bytes of `b`, where `n` is the length of the longest common
prefix of `a` and `b`.

To decide when to rotate parent nodes, define the **cost** of a parent node as
the size of a hash plus the encoded size of its separator. This approximates the
number of bytes that the parent node adds to a proof. The **total cost** of the
tree is the sum, over every parent node, of the parent's cost multiplied by the
number of leaves below it. A lower total cost generally means that the average
inclusion proof is smaller.

After adding or removing a leaf, the Transparency Log visits each parent node on
the leaf's direct path, from the bottom of the tree to the root. At each one, it
performs the single or double rotation that most reduces the tree's total cost,
or does nothing if no rotation reduces it. The effect of a rotation can be
computed from only the costs of the two or three parent nodes being rotated and
the number of leaves in the subtrees below them.

This approach produces an average leaf depth that's approximately the logarithm
of the number of leaves. The worst-case leaf depth with adversarial insertions
depends on the type of cipher suite used:

- When using one of the cipher suites defined for low-entropy labels, attackers
  are unable to predict which search keys will be created in response to a
  request. As a result, the worst-case leaf depth is the same as the
  average-case leaf depth.
- When using one of the cipher suites defined for high-entropy labels, attackers
  are able to predict which search keys will be created in response to a
  request. This allows them to submit only requests that disproportionately
  affect a specific target leaf. A targeted leaf can be pushed up to 44% deeper
  than the average leaf, corresponding to up to a 44% increase in the size of
  inclusion proofs for that leaf.
- When using one of the cipher suites defined for public labels, the same
  worst-case leaf depth bound of 44% above average still holds. However, since
  an attacker would fully control the search keys that are inserted in response
  to a request, they can choose search keys that force the inclusion proofs for
  a targeted leaf to contain arbitrarily long separators. To prevent this from
  being an issue in practice, it's necessary to have either a length restriction
  or a structural restriction on the labels that a Transparency Log will accept.

## Combined Tree

Log trees are desirable because they can provide efficient consistency proofs to
show verifiers that nothing has been removed from a log that was present in a
previous version. However, log trees can't be efficiently searched without
downloading the entire log. Prefix trees are efficient to search and can provide
inclusion proofs to show verifiers that the returned search results are
correct. However, it's not possible to efficiently prove that a new version of a
prefix tree contains the same data as a previous version with only new values
added.

In the combined tree structure, based on {{Merkle2}}, each label-version pair
stored by a Transparency Log corresponds to a search key in a prefix tree. This
prefix tree maps the label-version pair's search key to a commitment to the
label's value at that version. To allow users to track changes to the prefix
tree, a log tree contains a record of each version of the prefix tree along with
the timestamp of when it was published. With some caveats, this combined
structure supports both efficient consistency proofs and can be efficiently
searched.

The search key for a label-version pair is computed with a function specified by
the Transparency Log's cipher suite, as described in {{cipher-suites}}. Users
may not be able to execute this function themselves. To allow users to learn the
search key for a label-version pair and verify that it's correct, the
Transparency Log provides them with a **search key proof**. If users are able to
compute search keys themselves, search key proofs are empty.

Modifying the prefix tree changes its root value, and the updated root value is
then stored in a new log entry. While a Transparency Log implementation would
likely maintain a single logical prefix tree, the protocol often requires it to
perform lookups in different versions of the prefix tree. Each version is
identified by the log entry where its root value was stored.

~~~ aasvg
        o                                   o
   o----+----.                   o----------+---------o
  / \         \         ==>     / \            .------+----.
 /   \         |               /   \          /             \
/_____\   (T_n, PT_n)         /_____\   (T_n, PT_n)   (T_n+1, PT_n+1)
~~~
{: title="An example evolution of the log tree in the combined tree structure.
Every new log entry added contains the timestamp T_n of when it was created and
the new prefix tree root hash PT_n."}

An arbitrary number of label-version pairs can be added to or removed from the
prefix tree between subsequent log entries. Batching modifications together in
this way allows Transparency Logs to achieve significantly higher throughput
than if each log entry were limited to a single change.


# Updating Views of the Tree

As users interact with the Transparency Log over time, they will see many
different root hashes as the content of the log changes. It's necessary for
users to guarantee that the root hashes they observe are consistent with respect
to two important properties:

- If root hash B is shown after root hash A, then root hash B contains all the
  same log entries as A with any new log entries added to the rightmost edge of
  A.
- All log entries in the range starting from the rightmost log entry of A and
  ending at the rightmost log entry of B have monotonically increasing
  timestamps.

The first property is necessary to ensure that the Transparency Log never
removes a log entry after showing it to a user, as this would allow the
Transparency Log to remove evidence of its own misbehavior. The second property
ensures that all users have a consistent view of when each portion of the tree
was created. As will be discussed in later sections, users rely on log entry
timestamps to decide whether to continue monitoring certain labels and which
portions of the tree to skip when searching. Disagreement on when portions of
the tree were created can cause users to disagree on the value of a
label-version pair, introducing the same security issues as a fork.

Proving the first property, that the log tree is append-only, can be done by
providing a consistency proof from the log tree. Proving the second property,
that newly added log entries have monotonically increasing timestamps, requires
establishing some additional structure on the log's contents.

## Implicit Binary Search Tree

Intuitively, the leaves of the log tree can be considered a flat array
representation of a binary tree. This structure is similar to the log tree, but
distinguished by the fact that not all parent nodes have two children.

~~~ aasvg
                             X
                             |
                   .---------+---------.
                  /                     \
                 X                       X
                 |                       |
             .---+---.               .---+---.
            /         \             /         \
           X           X           X           X
          / \         / \         / \         /
         /   \       /   \       /   \       /
        X     X     X     X     X     X     X

Index:  0  1  2  3  4  5  6  7  8  9 10 11 12 13
~~~
{: title="A binary tree constructed from 14 entries in a log" }

The implicit binary search tree containing `n` entries can be defined
inductively. The index of the root log entry in the implicit binary search tree
is the greatest power of two, minus one, that is less than the size of the
log. That is `i_root = 2^floor(log2(n)) - 1`. The left
subtree is the implicit binary search tree of size `i_root`, i.e. the implicit
binary search tree for all elements with a smaller index than the root. The
right subtree is the implicit binary search tree of size `n-i_root-1`, but
offset with `i_root+1`. Initially, these will be all indices larger than the
root.

Users ensure that log entry timestamps are monotonic by enforcing that the
structure of this search tree holds. That is, users check that any timestamp
they observe in the root's left subtree is less than or equal to the root's
timestamp, and that any timestamp they observe in the root's right subtree is
greater than or equal to the root's timestamp, and so on recursively. Following
this tree structure ensures that users can detect misbehavior quickly while
minimizing the number of log entries that need to be checked.

As an example, consider a log with 50 entries. Instead of having the root be the
typical "middle" entry of `50/2 = 25`, the root would be entry 31. As new log
entries are added, users that interact with the Transparency Log will
consistently verify the timestamps of other log entries against that of entry 31
until the log roughly doubles in size and a new root is established at entry 63.

The protocol frequently refers to the **frontier** of the log, which is defined
as the root log entry followed by the root's right child, the right child's
right child, and so on until the rightmost log entry is reached. Using the same
example of a log with 50 entries, the frontier would be entries: `31, 47, 49`.

Example code for efficiently navigating the implicit binary search tree is
provided in {{appendix-implicit-search-tree}}.

## Algorithm {#update-view-algorithm}

Users retain the following information about the last tree head they've
observed:

1. The size of the log tree (that is, the number of leaves it contained).
2. The head values of the log tree's **full subtrees**. The full subtrees are
   the balanced subtrees which are as large as possible, meaning that they do
   not have another balanced subtree as their parent.
3. The log entries along the frontier.

When users make queries to the Transparency Log, they advertise the size of the
last tree head they observed. If the Transparency Log responds with an
updated tree head, it first provides a consistency proof to show that the new
tree head is an extension of the previous one. It then also provides the
following:

- In the new implicit binary search tree, compute the direct path of the log
  entry with index `size-1`, where `size` is the tree size advertised by the
  user. Provide the timestamp of each log entry in the direct path whose index
  is greater than or equal to `size`.
- The last of these log entries will lie on the new tree's frontier, unless
  there were no such log entries, in which case the log entry with index
  `size-1` lies on the new tree's frontier. Starting from this frontier log
  entry, compute the remainder of the frontier. That is, compute the log entry's
  right child, the right child's right child, and so on. Provide the timestamps
  for these log entries as well.

Users verify that the first timestamp is greater than or equal to the timestamp
of the rightmost log entry they retained, and that each subsequent timestamp is
greater than or equal to the one prior. This only requires users to verify a
logarithmic number of the newly added log entries' timestamps and guarantees
that two users with overlapping views of the tree will detect any violations.
While retaining only the rightmost log entry's timestamp would be sufficient for
this purpose, users retain all log entries along the frontier. The additional
data is retained to make later parts of the protocol more efficient.

For users that have never interacted with the Transparency Log before and don't
have a previous tree head to advertise, the Transparency Log simply provides the
log entries along the frontier. The user verifies that the timestamp of each is
greater than or equal to the one prior.

The Transparency Log also defines two durations: how far ahead and how far
behind the current time the rightmost log entry's timestamp may be. Users check
this as described in {{full-tree-head-verification}}, except in the case where
the log has undergone an immediate migration (as described in
{{Section 5.2 of ARCH}}).

In the immediate migration case, users receive the Transparency Log's final tree
head through a trustworthy channel and the Transparency Log permanently stops
adding new log entries. The Transparency Log only remains online so that users
can complete their monitoring of it, and users verify that any response from the
Transparency Log matches the final tree head received from the trustworthy
channel. Since no new entries are being added, the rightmost log entry's
timestamp will eventually fall outside the defined bounds and, as a result,
users no longer verify the freshness of the rightmost log entry.


# Binary Ladder

A **binary ladder** is a series of lookups, producing a series of inclusion and
non-inclusion proofs, from a single log entry's prefix tree. The purpose of a
binary ladder varies depending on the exact context in which it is provided, but
it is generally to establish some bound on the greatest version of a label that
existed as of a particular log entry. All binary ladders are variants of the
following series of lookups that exactly determines the greatest version of a
label that exists:

1. First, version `x` of the label is looked up, where `x` is a consecutively
   higher power of two minus one (0, 1, 3, 7, ...). This is repeated until the
   first non-inclusion proof is produced.
2. Once the first non-inclusion proof is produced, a binary search is conducted
   between the greatest version that was proved to be included and the version
   that was proved to not be included. Each step of the binary search produces
   either an inclusion or non-inclusion proof which guides the search left or
   right until it terminates.

As an example, if the greatest version of a label that existed in a particular
log entry was version 6, that would be established by the following: inclusion
proofs for versions 0, 1, 3, a non-inclusion proof for version 7, then followed
by inclusion proofs for versions 5 and 6. This series of lookups uniquely
identifies 6 as the greatest version that exists, in the sense that the
Transparency Log would be unable to prove a different greatest version to any
user.

While the description above may imply that the series of lookups is interactive,
this is not the case in practice. Users may receive one or more binary ladders,
corresponding to the same or different log entries, in a single query response.
The Transparency Log's query response always contains sufficient information to
allow users to predict the outcome of each lookup (inclusion or non-inclusion of
a particular version) in the binary ladder.

The greatest possible version is `2^32-1`. Any lookup for a greater version is
skipped and the algorithm above continues as if the lookup resulted in a
non-inclusion proof. Example code for computing the versions of a label that go
in a binary ladder is provided in {{appendix-binary-ladder}}.


# Greatest-Version Search

Users often wish to search for the "most recent" version, or the greatest
version, of a label. Since label owners regularly verify that the greatest
version is correctly represented in the log, this enables a relatively simple
approach to searching.

Users reuse the implicit binary search tree from {{implicit-binary-search-tree}}
to execute their search. This ensures that all users will check the same or
similar log entries when searching for a label, allowing the Transparency Log to
be monitored efficiently. This section additionally defines the concept of a
distinguished log entry, which is any log entry that label owners are required
to check for correctness. Given this, users can start their search at the
rightmost distinguished log entry and only consider new versions which have been
created since then.

## Reasonable Monitoring Window

Transparency Logs define a duration, referred to as the **Reasonable Monitoring
Window** (RMW), which is the frequency with which the Transparency Log generally
expects label owners to perform monitoring.

**Distinguished** log entries are chosen according to the recursive algorithm
below, such that there is roughly one per every interval of the RMW:

1. Take as input: a log entry, the timestamp of a log entry to its left, and the
   timestamp of a log entry to its right.
2. If the right timestamp minus the left timestamp is less than the Reasonable
   Monitoring Window, terminate the algorithm. Otherwise, declare that the given
   log entry is distinguished and then:
3. If the given log entry has a left child in the implicit binary search tree,
   recurse to its subtree by executing this algorithm with: the given log
   entry's left child, the given left timestamp, and the timestamp of the given
   log entry.
4. If the given log entry has a right child, recurse to its subtree by executing
   this algorithm with: the given log entry's right child, the timestamp of the
   given log entry, and the given right timestamp.

The algorithm is initialized with these parameters: the root node in the
implicit binary search tree, the timestamp 0, and the timestamp of the rightmost
log entry. Note that step 2 is specifically "less than" and not "less than or
equal to"; this ensures that every log entry is distinguished when the RMW is
zero.

This process for choosing distinguished log entries ensures that they are
**regularly spaced**, in the sense that they reliably occur at roughly the same
interval as the Reasonable Monitoring Window regardless of variations in how
quickly new log entries are added. Having irregularly spaced distinguished log
entries would risk either overwhelming label owners with a large number of them,
or delaying consensus between users by having arbitrarily few.

This process also makes distinguished log entries **stable**: once a
log entry is chosen to be distinguished, it will never stop being distinguished.
This ensures that, if a user looks up a label and checks consistency with some
distinguished log entry, this log entry can't later avoid inspection by the
label owner by losing its distinguished status.

In the case where the Transparency Log has undergone an immediate migration (see
{{Section 5.2 of ARCH}}), all log entries on the log's frontier are additionally
considered distinguished. This is intended to detect any potentially malicious
versions of a label that were created after the rightmost distinguished log
entry, as these versions wouldn't otherwise be able to be fully monitored before
the log is shutdown.

## Binary Ladder {#search-binary-ladder}

To perform a search, users need to be able to inspect individual log entries and
determine the greatest version of the label that was present in the prefix tree
at that time. Specifically, they need to be able to determine if the greatest
version of the label was greater than, equal to, or less than their **target
version**.

This is accomplished by having the Transparency Log provide a binary ladder from
the log entry. Binary ladders provided for the purpose of searching the tree are
called **search binary ladders** and follow the series of lookups described in
{{binary-ladder}}, but with two optimizations:

First, the series of lookups ends after the first inclusion proof for a version
greater than the target version, or the first non-inclusion proof for a version
less than or equal to the target version. Providing additional lookups is
unnecessary, since the user only needs to know whether the greatest version of
the label that exists is greater than, equal to, or less than the target
version, rather than its exact value. However, note that the binary ladder
continues after receiving an inclusion proof for a version **equal** to the
target version, as this is often needed to determine whether or not any versions
greater than the target version exist.

Second, depending on the context in which the binary ladder is provided, the
Transparency Log may omit inclusion proofs for any versions where another
inclusion proof for the same version was already provided in the same query
response for a log entry to the left. Similarly, the Transparency Log may omit
non-inclusion proofs for any versions of the label where another non-inclusion
proof for the same version was already provided in the same query response for a
log entry to the right. Whether or not these lookups are omitted is specified in
context.

## Algorithm {#gv-algorithm}

The algorithm for performing a greatest-version search is described below as a
recursive algorithm. It starts at the rightmost distinguished log entry, or the
root of the implicit binary search tree if there are no distinguished log
entries, and then recurses down the remainder of the frontier, each time
starting back at step 1:

1. Obtain a search binary ladder from the current log entry where the target
   version is the claimed greatest version of the label, omitting redundant
   lookups.
2. Verify that the binary ladder terminates in a way that is consistent with the
   claimed greatest version of the label. That is, verify that every lookup for
   a version greater than the target version results in a non-inclusion proof.
   If this is the rightmost log entry, additionally verify that every lookup for
   a version less than or equal to the target version results in an inclusion
   proof.
3. If this is not the rightmost log entry, recurse to the log entry's right
   child.

The terminal log entry of the search is defined as the leftmost log entry
inspected that contains the greatest version of the label. If the Transparency
Log is deployed in Contact Monitoring mode and the terminal log entry of the
search is to the right of the rightmost distinguished log entry, the user MUST
monitor the label as described in {{monitoring-the-tree}}.


# Fixed-Version Search

When searching the combined tree structure described in {{combined-tree}} for a
specific version of a label, users essentially perform a binary search for the
first log entry where the prefix tree contained the target version of the label.
This search may terminate early if the user discovers a log entry where the
target version of the label is the greatest that exists, as this is assumed to
have been verified by the label owner (discussed in {{monitoring-the-tree}}).

## Maximum Lifetime

A Transparency Log operator MAY define a maximum lifetime for log entries. If
defined, it must be greater than zero and greater than the RMW. Whether a log
entry is expired is determined by subtracting the timestamp of the log entry in
question from the timestamp of the rightmost log entry and checking if the
result is greater than or equal to the defined duration.

A user executing a search may arrive at an expired log entry in one of two
ways: The user may have inspected a log entry which is **not** expired and
decided to recurse to the log entry's left child, which is expired.
Alternatively, the root log entry might be expired, in which case the user
would've started their search at an expired root log entry.

Regardless of how the user arrived at the expired log entry, the user's next
step is always to recurse to the log entry's right child (if one exists) without
receiving a binary ladder. As a result, a fixed-version search never requires a
binary ladder from an expired log entry, and the only expired log entries that
it inspects are the rightmost expired log entry and those in that log entry's
direct path.

This allows the Transparency Log to delete most of the data related to expired
log entries. Specifically, it may delete:

- Any prefix tree node that is not part of the prefix tree of an unexpired log
  entry.
- Any log entry other than the rightmost expired log entry and those in that log
  entry's direct path.
- The value of any log tree node whose subtree contains only expired log
  entries, unless the node is in the copath of an expired log entry that must be
  retained.

## Algorithm {#fv-algorithm}

The algorithm for performing a fixed-version search is described below as a
recursive algorithm. It starts with the root log entry, as defined by the
implicit binary search tree, and then recurses to left or right children, each
time starting back at step 1.

1. If the log entry is expired, recurse to the log entry's right child. If the
   log entry does not have a right child, proceed to step 6.

2. Obtain a search binary ladder from the current log entry for the target
   version, omitting redundant lookups as described in {{search-binary-ladder}}.
   Determine whether the binary ladder indicates a greatest version of the label
   that is greater than, equal to, or less than the target version.

3. If the binary ladder indicates a greatest version less than the target
   version (that is, if it contains a non-inclusion proof for a version less
   than or equal to the target version), then recurse to the log entry's right
   child. If the log entry does not have a right child, proceed to step 6.

4. If the binary ladder indicates a greatest version greater than the target
   version (that is, if it contains an inclusion proof for a version greater
   than the target version), then recurse to the log entry's left child. If the
   log entry does not have a left child, proceed to step 6.

5. If the binary ladder indicates a greatest version equal to the target version
   (that is, it contains inclusion proofs for all expected versions less than or
   equal to the target and non-inclusion proofs for all expected versions
   greater than the target), then:

   1. If there are no expired log entries in the current log entry's direct
      path, then terminate the search successfully.

   2. Otherwise, identify whether the log entry itself is distinguished, or
      whether there are any unexpired distinguished log entries in its direct
      path and to its left. If yes, terminate the search successfully. If no,
      terminate the search with an error indicating that the target version of
      the label is expired.

6. If this step is reached, the search has terminated without finding an
   unexpired log entry where the target version is the greatest that exists. In
   this case, out of all the log entries inspected, identify the leftmost one
   where the binary ladder indicated a greatest version greater than the target
   version.

   1. If there is no such log entry, terminate the search with an error
      indicating that the target version of the label does not exist.

   2. If any expired log entries were encountered in the search, identify
      whether any of the log entries inspected by the search are unexpired,
      distinguished, and to the left of the identified log entry. If no such log
      entries exist, terminate the search with an error indicating that the
      target version of the label is expired.

      Clients must not accept a proof where the identified log entry is itself
      the leftmost unexpired and distinguished log entry. Since the target
      version is not the greatest that exists in the log entry, it may not have
      been checked for correctness by the label owner.

   3. Otherwise, look up the target version of the label in the log entry's
      prefix tree. If the result is a non-inclusion proof, terminate the search
      with an error indicating that the requested version of the label does not
      exist. If the result is an inclusion proof, terminate the search
      successfully.

The terminal log entry of the search is defined as the log entry that triggered
step 5, or the log entry identified in step 6. If the Transparency Log is
deployed in Contact Monitoring mode and the terminal log entry of the search is
to the right of the rightmost distinguished log entry (defined in
{{reasonable-monitoring-window}}), the user MUST monitor the label as described
in {{monitoring-the-tree}}.


# Monitoring the Tree

As new entries are added to the log tree, the search path that's traversed to
find a specific version of a label may change. New intermediate nodes may be
established between the search root and the terminal log entry, or a new search
root may be created. The goal of monitoring a label is to efficiently ensure
that, when these new parent nodes are created, they're created correctly such
that searches for the same versions of a label continue producing the same
results.

Label owners must monitor their labels regularly, ensuring that past versions of
the label are still correctly represented in the log and that any new versions
of the label are permissible, alerting the user if not.

If the Transparency Log is deployed in Contact Monitoring mode, then the users
that looked up a label (either through a fixed-version or greatest-version
search) are also sometimes required to monitor the label. Specifically, if a
user looks up a label and the terminal log entry of their search is to the right
of the rightmost distinguished log entry, the user must regularly monitor the
label-version pair until its monitoring path intersects a distinguished log
entry. That is, until a new distinguished log entry is established to its right
and the two log entries are verified to be consistent. The purpose of this
monitoring is to ensure that the label-version pair is not removed or obscured
by the Transparency Log before the label owner has had an opportunity to detect
it.

If the Transparency Log is deployed with a Third-Party Auditor or Third-Party
Manager, this monitoring is unnecessary assuming that either the Service
Operator or the Third Party is honest. However, the user MAY still perform it
to detect collusion between the Service Operator and the Third Party.

If a user looks up a label and the terminal log entry of their search is either
a distinguished log entry or to the left of any distinguished log entry,
monitoring is never necessary. In this case, the only state that would be
retained from the query would be the tree head, as discussed in
{{updating-views-of-the-tree}}.

"Regular" monitoring SHOULD be performed roughly as frequently as the RMW and
MUST, if at all possible, happen more frequently than the log entry maximum
lifetime.

## Binary Ladder

Similar to the algorithm for searching the tree, the algorithms for monitoring
the tree require a way to prove that the greatest version of a label stored in
a particular log entry's prefix tree is greater than or equal to a **target
version**. The target version in this case is the version of the label that the
user is monitoring. Unlike in a search though, users already know that the
target version of the label exists and only need proof that there hasn't been
an unexpected downgrade.

Binary ladders provided for the purpose of monitoring are called **monitoring
binary ladders** and follow the series of lookups described in
{{binary-ladder}}, omitting any lookup for a version greater than the target
version. As a result, all lookups in the binary ladder will result in an
inclusion proof if the Transparency Log is behaving honestly.

## Contact Algorithm

For each label that a user monitors, they retain the following state in
addition to the state described in {{update-view-algorithm}}:

1. The **monitoring map**: a map from a position in the log to the greatest
   version of the label proven to exist at that position.
2. The **version cache**: the search key and commitment for each version of the
   label that would be looked up in a monitoring binary ladder targeting any
   version in the monitoring map.

The monitoring map is initially empty. When a user verifies a search for a label
in Contact Monitoring mode, they add a mapping from the position of the terminal
log entry to the version returned by the search. If the version is already in
the map, the map is left unchanged. Otherwise, if the position is already in the
map, the greater of the two versions is kept.

The user populates the version cache with the search keys and commitments
obtained while verifying the search. As the map is updated, the user can
discard entries that are no longer needed for any of the monitoring binary
ladders.

To update this map, users receive the most recent tree head from the
Transparency Log and follow these steps for each entry in the map, from
rightmost to leftmost log entry:

1. Determine if the log entry is distinguished. If so, leave the
   position-version pair in the map and move on to the next map entry.

2. Compute the ordered list of log entries to inspect:
   1. Initialize the list by setting it to be the log entry's direct path in the
      implicit binary search tree based on the current tree size.
   2. Remove all entries that are to the left of the log entry.
   3. If any of the remaining log entries are distinguished, terminate the list
      just after the first distinguished log entry.
   4. If the Contact Monitoring operation is being executed in the context of an
      Owner Monitoring operation, and the log entry in the monitoring map is
      equal to or to the right of the owner's advertised `start` position, skip
      inspecting the final distinguished log entry. This log entry will be
      inspected by the algorithm in {{owner-monitor-algorithm}}.

3. For each log entry in the computed list, from left to right:

   1. Check if this log entry had an entry in the original (unmodified)
      monitoring map, or if a binary ladder from this log entry has already been
      provided in the same query response. If so:
      1. If the original monitoring map entry had a greater associated version,
         or if the previously provided binary ladder had a greater target
         version, then this version of the label no longer needs to be
         monitored. Remove the position-version pair with the lesser version
         from the map and move on to the next map entry.
      2. If it had a target version less than or equal to that of the current
         map entry, terminate and return an error to the user.

   2. Obtain a monitoring binary ladder from this log entry where the target
      version is the version currently in the map. Verify that all expected
      lookups are present and all show inclusion.

   3. If the above check fails, terminate and return an error to the user.
      Otherwise, remove the current position-version pair from the map and
      replace it with a new one for the position of the log entry that the
      binary ladder came from.

Once the map entries are updated according to this process, the final step of
monitoring is to remove all mappings where the position corresponds to a
distinguished log entry. All remaining entries will be non-distinguished log
entries lying on the log's frontier.

This algorithm works by progressively moving up the implicit binary search tree
as new intermediate or root nodes are established, and verifying that they're
constructed correctly. Once a distinguished log entry is reached and
successfully verified, monitoring is no longer necessary and the corresponding
entry is removed from the map.

Users will often be able to execute the monitoring process, at least partially,
with the output of a fixed-version or greatest-version search for the label.
This may reduce the need for monitoring-specific requests. It is also worth
noting that the work required to monitor several versions of the same label
scales sublinearly because the direct paths of the different versions will often
intersect. Intersections reduce the total number of entries in the map and
therefore the amount of work that will be needed to monitor the label from then
on.

## Owner Algorithm

### Initialization {#owner-init-algorithm}

Label owners initialize their state by providing the Transparency Log with a
**starting position** corresponding to the log entry where they wish their
ownership of the label to begin. This starting position must correspond to an
unexpired distinguished log entry. Alternatively, label owners may omit the
starting position to indicate that they wish to own the label from the start of
the log's existence. The user then executes the following algorithm:

1. Compute the list of log entries to inspect: this list starts with the log
   entry at the requested starting position, followed by the log entries that
   are on the starting position's direct path and to its left, ending just
   before the first expired log entry. If no starting position was provided,
   this list is empty.

2. Obtain the greatest version of the label that existed as of each of these log
   entries. If the label did not exist, no value is provided. Verify that each
   version is less than or equal to the one prior.

3. Obtain search key proofs for version zero of the label and all other
   versions of the label that would appear in a search binary ladder where the
   target version was any of the versions given in step 2.

4. Obtain the commitment to the label's value at each version where a search
   key proof was provided in step 3 and the version is understood to exist
   based on the information provided in step 2.

5. Obtain a search binary ladder from each log entry in the list computed in
   step 1 where the target version is the corresponding version given in step 2,
   or zero if no version was given, without omitting redundant lookups. Verify
   that each binary ladder terminates in a way that is consistent with the
   claimed greatest version of the label. If no version was given, this means
   verifying that the binary ladder consists of a single non-inclusion proof
   for version zero.

If any new versions of the label were created after the requested starting
position, the label owner will need to process each of these individually as
described in {{updating-a-label}}.

If no starting position was provided, the algorithm above inspects no log
entries and only provides the search key proof for version zero of the label.
The label owner's state then reflects that no log entries have been verified and
that no versions of the label are known. The label owner processes every existing
version of the label, starting with the one created first, as described in
{{updating-a-label}}.

Note that versions of the label that already exist at the starting position are
accepted as the label owner's initial state, rather than being verified
individually. As a result, not providing a starting position is the only way for
a label owner to verify versions of the label created in log entry 0. Providing
a starting position of 0 would accept those versions as given, and only versions
created in later log entries would be verified.

### Monitoring {#owner-monitor-algorithm}

Once the label owner has fully initialized their state, through the algorithm
in {{owner-init-algorithm}} and by processing any remaining new versions, they
can begin regular monitoring. The label owner advertises to the Transparency Log
the greatest version of the label that they're aware of and the rightmost
distinguished log entry that they've verified is correct. For a number of
subsequent distinguished log entries, the Transparency Log provides a binary
ladder proving that no new unexpected versions of the label exist. If the label
owner hasn't verified any distinguished log entry, the Transparency Log starts
with the leftmost distinguished log entry that exists. This is described below
as a recursive algorithm, starting with the root log entry:

1. If the current log entry is not distinguished, stop.

2. If the user advertised a log entry, and the current log entry's index is less
   than or equal to that of the log entry advertised by the user:
   1. If the current log entry has a right child, recurse to the right child.
   2. Regardless of the outcome of step 1, stop.

3. If the current log entry has a left child, recurse to the left child.
   Afterwards, proceed to step 4.

4. If a stop condition has been reached, stop. From a user's perspective, the
   only stop condition is having consumed all of the Transparency Log's
   response. The Transparency Log may stop at this point if the greatest version
   of the label present at this log entry is greater than the version advertised
   by the user, if the user's ownership of the label was terminated prior to
   this point (see {{owner-termination}}), or if a maximum output size has been
   reached.

5. Obtain a search binary ladder from the current log entry where the target
   version is the greatest version of the label expected to exist at this point
   according to the label owner's local state, without omitting redundant
   lookups. Verify that the binary ladder terminates in a way that is consistent
   with the expected version being the greatest that exists. If no version of
   the label is expected to exist at this point, the target version is zero and
   the user verifies that the binary ladder consists of a single non-inclusion
   proof for version zero.

6. If the current log entry has a right child, recurse to the right child.

To avoid excessive load, the Transparency Log SHOULD limit the number of
distinguished log entries that it provides binary ladders for in a single
response. Users repeatedly query the Transparency Log until they detect that the
above algorithm has either hit an unresolvable error or successfully reached the
rightmost distinguished log entry.

Since this algorithm checks only distinguished log entries for correctness,
label owners use it in conjunction with the algorithm in {{contact-algorithm}}
to ensure the correctness of updates that occur between distinguished log
entries.

### Termination {#owner-termination}

The Service Operator can terminate a user's ownership of a label as of any log
entry that meets these criteria:

- The log entry is distinguished,
- the log entry is at or to the right of the rightmost distinguished log entry
  that the user has verified (the starting position in {{owner-state}}), and
- the log entry is to the right of any log entry from which the user has
  processed an `UpdateResponse`.

This log entry is referred to as the user's **ending position**. How the ending
position is chosen and communicated to the user is left to the application. Once
a user's ownership has been terminated, they may complete their monitoring of it
by:

1. Processing each new version of the label that was created at or before the
   ending position, as described in {{updating-a-label}}.
2. Executing the algorithm in {{owner-monitor-algorithm}} until it reaches the
   ending position, and the algorithm in {{contact-algorithm}} until it
   terminates.

Since the ending position is a distinguished log entry, a subsequent owner of
the label may use it as their starting position. This ensures that every
distinguished log entry is checked by one of the two label owners, with no gap
between the end of one user's ownership and the start of the next.

### State Summary {#owner-state}

For each label that a user owns they retain the following state, in addition to
the state described in {{update-view-algorithm}}:

1. The **starting position**: the position of the rightmost distinguished log
   entry that the label owner has verified to be correct. It is initialized to
   the starting position chosen in {{owner-init-algorithm}}, and is absent if no
   starting position was chosen and no log entry has been verified yet.

2. The **previous versions**: the greatest version of the label that exists at
   the starting position, and the greatest version of the label that exists at
   each unexpired log entry that is in the starting position's direct path and
   to its left.

3. The **update positions**: for each version of the label created after the
   starting position, the position of the log entry where it was created.

4. The **contact monitoring map**, as described in {{contact-algorithm}}. This
   tracks new versions of the label that were created in log entries that were
   not distinguished at the time they were processed, and that have not yet
   been verified to be correctly represented in a distinguished log entry.

5. The **version cache**: the search key for each version of the label that
   would be looked up in any of the following binary ladders, along with the
   corresponding commitment if that version exists:
   - A search binary ladder targeting the greatest version (or version 0, if no
     version exists) of the label at the starting position.
   - A search binary ladder targeting any version whose position is in the
     update positions.
   - A monitoring binary ladder targeting any version in the contact monitoring
     map.

6. If the Transparency Log is deployed with a Third-Party Manager, the
   **version hint**, if any, described in {{owner-monitor-operation}}.

After executing the algorithm in {{owner-monitor-algorithm}}, the label owner's
state is updated as follows:

- The starting position advances to the rightmost distinguished log entry that
  was verified.

- The previous versions are recomputed for the new starting position. Any log
  entry in the new starting position's direct path that is to the left of the
  old starting position is also in the old starting position's direct path, so
  its greatest version can be copied from the old previous versions. For every
  other log entry, the greatest version at that position is inferred from the
  update positions.

- The update positions are updated by removing any that are at or to the left of
  the new starting position.

- The version cache is pruned of entries that are no longer required. New
  entries are only added to the version cache by the algorithm in
  {{update-algorithm}}.

The contact monitoring map and the version hint are the only pieces of owner
state that are not modified by {{owner-monitor-algorithm}}. The contact
monitoring map is instead maintained by the algorithm in {{contact-algorithm}},
and the version hint as described in {{owner-monitor-operation}}.

# Updating a Label

As discussed in {{ARCH}}, a label owner is the authoritative source for a
label's contents and must either initiate all changes to the label's value
themself or at least be informed of changes afterwards. This section describes
the mechanism by which label owners ensure that new versions of a label are
inserted correctly into the Transparency Log. Label owners follow this
process for every new version of a label that is created after their ownership
begins, processing each new version of the label in the order they were created.

## Algorithm {#update-algorithm}

Whenever a log entry is added to the Transparency Log that contains some new
versions of a label, the Transparency Log informs the label owner of the
following:

- The index of the log entry where the new versions were inserted.
- The commitment opening that was chosen for each new version of the label.
- If the Transparency Log is deployed with a Third-Party Manager, the signature
  produced by the Service Operator over each new version.
- Search key proofs for the following versions of the label:
  - Compute the set of all versions that would be contained in a search binary
    ladder for the new greatest version of the label.
  - If more than one new version of the label was created, additionally include
    each of these individual versions.
  - Of the versions matching the two criteria above, omit any versions that
    would be contained in a search binary ladder for the previous greatest
    version of the label, as the label owner retains these search keys in their
    owner state (see {{owner-state}}). If there was no previous greatest version
    of the label, omit only version zero.

To ensure that the new versions of the label were inserted correctly, the label
owner considers the Transparency Log as it existed at two points in time: The
first is the **previous tree**, which is defined as the log tree up to but
excluding the log entry where the new versions were added. If the new versions
of the label were added in log entry 0, the previous tree is empty. The second
is the **current tree**, which is defined as the log tree as it is currently
presented to the user, containing the new log entry and potentially other log
entries to its right. Given this, the user executes the following algorithm:

1. If the previous tree is empty, skip to step 3. Otherwise, starting from the
   root log entry of the previous tree, proceed down the frontier of the
   previous tree and identify the first log entry that is not distinguished in
   the current tree. If there is no such log entry, skip to step 3.

2. Starting from the identified log entry, proceed down the remainder of the
   previous tree's frontier from left to right:

   1. If the current log entry's index is less than or equal to the index of the
      log entry where the previous greatest version was inserted (if any), skip
      inspecting this log entry. A binary ladder from this log entry was already
      verified when a previous version of the label was processed.

   2. Obtain a search binary ladder from the current log entry where the target
      version is the previous greatest version of the label that existed, or zero
      if no version of the label existed. Lookups that would be omitted in a
      greatest-version search of the previous tree are also omitted here.

      Matching the ladder omission rules of a greatest-version search has two
      important implementation considerations. First, it means that lookups that
      would occur in log entries that were skipped by step 2.1 will still be
      omitted as if the log entries had been inspected. The result of each such
      lookup is determined by the expected greatest version at the skipped log
      entry, as computed from the owner's state. Second, it means that
      the possible expiration of any of the log entries on the previous tree's
      frontier is not considered, as it would also not be considered in a
      greatest-version search.

   3. Verify that the binary ladder terminates in a way that is consistent with
      the previous greatest version of the label being the greatest that
      exists. If no version of the label existed, verify that the binary ladder
      consists of a single non-inclusion proof for version zero.

3. If the log entry where the new versions were added is distinguished in the
   current tree, and if there are any new versions of the label that would not
   be looked up in a search binary ladder for the new greatest version, obtain a
   `PrefixProof` from the log entry for those versions in ascending order by
   version. Verify that all lookups result in an inclusion proof.

   If all checks succeed, the label owner retains the position and new greatest
   version of the label for later verification with the algorithm in
   {{owner-monitor-algorithm}}.

4. If the log entry where the new versions were added is not distinguished in
   the current tree, obtain a `PrefixProof` from it with lookups corresponding
   to a search binary ladder where the target version is the new greatest
   version of the label, omitting redundant lookups. Lookups that were omitted
   in step 2.2, including those that would have occurred in log entries skipped
   by step 2.1, are considered redundant here as well, even though they were not
   provided in the same query response. Verify that all lookups terminate in a
   way that is consistent with the new greatest version of the label being the
   greatest that exists.

   Additionally, if there are any new versions of the label that were created in
   this log entry but that weren't included in the search binary ladder, obtain
   a second `PrefixProof` from the log entry with those lookups in ascending
   order by version. Verify that all lookups result in an inclusion proof.

   If all checks succeed, the label owner retains the position and new greatest
   version of the label for later verification with the algorithm in
   {{owner-monitor-algorithm}}. The
   label owner additionally inserts a new entry into their contact monitoring
   map, discussed in {{contact-algorithm}}, that maps the log entry to the new
   greatest version of the label. Any existing entries in the map for log
   entries that are in the direct path of this one, to its right, and for a
   lesser or equal version, are removed.

In essence, this algorithm has two phases. The first phase is doing a
greatest-version search in the previous tree. This is necessary to prevent forms
of misbehavior where a Transparency Log might create a malicious version of a
label, later change the corresponding value to something non-malicious, and try
to only inform the label owner of the non-malicious value. The second phase is
verifying how the new versions of the label were created in the claimed log
entry. This depends on whether the log entry is distinguished or not to minimize
redundant lookups with the algorithm in {{owner-monitor-algorithm}}.


# Walking Distinguished Heads

There are many cases in KT where it can be useful to allow a user to walk the
most recently issued distinguished log entries. One particular case where this
is useful is in deployments that rely on credentials, explained further in
{{CREDENTIALS}}. It can also be helpful for new label owners, running the <!-- TODO: Update citation -->
algorithm in {{owner-init-algorithm}}, in deciding what they want their
"starting" log entry to be. And perhaps most importantly, walking the recent
distinguished log entries gives users common reference points in the log tree
and allows them to verify that they aren't being shown a fork.

## Algorithm {#distinguished-algorithm}

Walking the recent distinguished log entries is essentially done as a
right-to-left depth-first search in the log tree. Users and the Transparency Log
share an application-defined concept of what a "recent" distinguished log entry
is, and enumerate all of the log entries that meet this definition. Users can
optionally provide the Transparency Log with a **stopping position**
corresponding to a point where the enumeration can stop early if hit.

This is described below as a recursive algorithm, starting with the root log
entry:

1. If the current log entry is not distinguished, stop.
2. If the current log entry has a right child, recurse to the right child.
3. If a stopping position was provided and the current log entry's position is
   less than or equal to the requested stopping position, stop.
4. If the current log entry doesn't meet the application's definition of
   "recent", stop.
5. If the current log entry has a left child, recurse to the left child.

A distinguished log entry is considered "recent" if subtracting its timestamp
from the timestamp of the rightmost log entry yields a value less than an
application-defined duration, referred to as the **Recency Period** (RP). The
Recency Period MUST be greater than zero and greater than or equal to the RMW.
This ensures that there is always at least one recent distinguished log entry.
If the Transparency Log has defined a maximum lifetime for log entries, the
Recency Period MUST be less than or equal to the maximum lifetime, ensuring that
no expired log entry is considered recent.

When choosing a Recency Period, applications should consider the primary
use-cases impacted by their choice:

- **Credentials** ({{CREDENTIALS}}): All credentials are based on a recent
  distinguished log entry, and can only be verified by a recipient that also
  considers that log entry recent. In this context, the Recency Period
  corresponds directly to how long credentials should be valid for. A longer
  Recency Period allows credentials to remain valid for longer, meaning senders
  need to refresh their credentials less often. However, it also means that
  credentials presenting outdated versions of labels will be accepted for
  longer.

- **Fork detection** ({{fork-detection}}): To detect forks, users compare their
  views of the log tree, relying on the recent distinguished log entries as
  common points of reference. However, users refresh their views of the tree at
  different times, and the view presented by the Transparency Log may be ahead
  of or behind the user's local clock. As such, different users will have newer
  or older views of the tree. A Recency Period that is too short could be
  overwhelmed by the differences between these views, and prevent users from
  successfully comparing their views of the tree even though the Transparency
  Log has not misbehaved. The minimum Recency Period for reliable fork detection
  is computed in the following subsection.

## Detecting Forks {#fork-detection}

As discussed in {{Section 3.4 of ARCH}}, two of the primary ways that a user can
detect the existence of a fork are through either an anonymous channel, or some
form of direct peer-to-peer communication. Both of these approaches rely on
exchanging root values of the log tree in a way where the Transparency Log can't
reliably partition users.

To compute the log tree root values to exchange, a user follows the algorithm in
{{distinguished-algorithm}}, using data provided through the same channel that
the user typically interacts with the Transparency Log. The user then computes
the log tree root value at each point where one of the recent distinguished log
entries is the rightmost log entry.

Users then obtain the same information either by requesting it over their
anonymous channel, or through direct peer-to-peer communication. If bandwidth is
a concern, the information exchanged can be a `DistinguishedHead` structure
containing just the list of root values in left-to-right order. Alternatively, a
signed query response (a `DistinguishedResponse`) could be exchanged, which
would provide non-repudiable evidence of misbehavior if detected.

~~~ tls-presentation
struct {
  HashValue heads<V>;
} DistinguishedHead;
~~~

The list of root values determined from the authenticated channel, and the list
of root values received over the partition-resistant channel, may be of
different lengths. They are verified by checking that the two lists can be
aligned such that they have at least one root value in common and every root
value where they overlap is equal. That is, a suffix of one list is a prefix of
the other, or one list is contained within the other. Example code for this is
provided below:

~~~ python
def compare_roots(roots_a, roots_b):
    # Try every alignment of roots_b relative to roots_a where the two lists
    # overlap by at least one root value.
    for offset in range(1 - len(roots_b), len(roots_a)):
        start = max(offset, 0)
        end = min(len(roots_a), offset + len(roots_b))
        if roots_a[start:end] == roots_b[start-offset:end-offset]:
            return True

    raise Exception('no valid overlap found')
~~~

For fork detection to be reliable, the two lists of root values need to have at
least one root value in common whenever the Transparency Log has not misbehaved.
If users refresh their view of the recent distinguished log entries at least
once every `R` milliseconds, and the maximum expected difference between two
users' clocks is `clock_skew`, then the difference between two views of the tree
is at most `R + max_ahead + max_behind + clock_skew`.

In the older of the two views, the rightmost distinguished log entry has a
timestamp within the RMW of that view's rightmost log entry. Since distinguished
log entries are stable, this log entry is also distinguished in the newer view.
Therefore, if the Recency Period satisfies:

~~~
RP >= R + RMW + max_ahead + max_behind + clock_skew
~~~

then this log entry is recent in both views, and both lists contain its root
value. When users refresh their view once per RMW, this is `RP >= 2*RMW +
max_ahead + max_behind`. Applications that support fork detection MUST use a
Recency Period at least this long.


# Cryptographic Computations

## Cipher Suites

Each Transparency Log uses a single fixed cipher suite, chosen when it is
initially created, that specifies the following primitives and parameters for
cryptographic computations:

* A hash algorithm
* A signature algorithm
* A **search key function** that deterministically maps a label-version pair to
  a search key in the prefix tree. If this function requires a private key,
  meaning that users can't execute it themselves, the cipher suite also
  specifies how to produce a search key proof and how to verify it with the
  corresponding public key.
* `Np`: The size in bytes of a search key proof
* `Nc`: The size in bytes of commitment openings
* `Kc`: A fixed string of bytes used in the computation of commitments

The hash algorithm is used to calculate intermediate and root values of hash
trees. The signature algorithm is used for signatures from both the Service
Operator and the Third Party, if one is present.

When applications have low-entropy labels that can easily be guessed, the search
key function is typically defined as a Verifiable Random Function (VRF). In this
case, `Configuration.search_key_public_key` contains the VRF public key and `Np`
is the size of the VRF proof. When applications have high-entropy or public
labels where guessing them is not a concern, the search key function is
typically defined as a hash function or as the identity function. In these
cases, `Configuration.search_key_public_key` is empty and `Np` is 0.

Throughout the document, `Hash.Nh` denotes the output length in bytes of the
current cipher suite's hash function.

Cipher suites are represented with the CipherSuite type and are defined in
{{cipher-suite-definitions}}.

## Tree Head Signature

The head of a Transparency Log, which represents its most recent state, is
encoded as:

~~~ tls-presentation
struct {
  uint64 tree_size;
  opaque signature<V>;
} TreeHead;
~~~

where `tree_size` is the number of log entries. If the Transparency Log is
deployed in Third-Party Management mode, then the public key used to verify the
signature belongs to the Third-Party Manager; otherwise the public key used
belongs to the Service Operator.

The signature itself is computed over a `TreeHeadTBS` structure, which
incorporates the log's current state as well as long-term log configuration:

~~~ tls-presentation
enum {
  reserved(0),
  contactMonitoring(1),
  thirdPartyManagement(2),
  thirdPartyAuditing(3),
  (255)
} DeploymentMode;

struct {
  CipherSuite ciphersuite;
  DeploymentMode mode;
  opaque signature_public_key<V>;
  opaque search_key_public_key<V>;

  select (Configuration.mode) {
    case thirdPartyManagement:
      opaque leaf_public_key<V>;
    case thirdPartyAuditing:
      uint64 max_auditor_lag;
      uint64 auditor_start_pos;
      opaque auditor_public_key<V>;
  };

  uint64 max_ahead;
  uint64 max_behind;
  uint64 reasonable_monitoring_window;
  optional<uint64> maximum_lifetime;
} Configuration;

struct {
  Configuration config;
  uint64 tree_size;
  opaque root[Hash.Nh];
} TreeHeadTBS;
~~~

The `ciphersuite` field contains the cipher suite for the Transparency Log,
chosen from the registry in {{kt-cipher-suites}}. The `mode` field specifies
whether the Transparency Log is deployed in Contact Monitoring mode, or with a
Third-Party Manager or Auditor. The `signature_public_key` field contains the
public key to use for verifying signatures on the `TreeHeadTBS` structure. The
`search_key_public_key` field contains the public key to use when verifying the
proofs in `BinaryLadderStep.proof`, described in {{search}}, that the search key
function was executed correctly.

If the deployment mode specifies a Third-Party Manager, a public key is provided
in `leaf_public_key`. This public key is used to verify the Service Operator's
signature on modifications to the Transparency Log, as described in
{{update-format}}.

If the deployment mode specifies a Third-Party Auditor, the maximum amount of
time in milliseconds that the auditor may lag behind the most recent version of
the Transparency Log is provided in `max_auditor_lag`. The position of the first
log entry that the auditor started processing is provided in
`auditor_start_pos`. A public key for verifying the auditor's signature on views
of the Transparency Log is provided in `auditor_public_key`.

The `max_ahead` and `max_behind` fields contain the maximum amount of time in
milliseconds that a tree head may be ahead of or behind the user's local clock
without being rejected. The `reasonable_monitoring_window` contains the
Reasonable Monitoring Window, defined in {{reasonable-monitoring-window}}, in
milliseconds. If the Transparency Log has chosen to define a maximum lifetime
for log entries, per {{maximum-lifetime}}, this duration in milliseconds is
stored in the `maximum_lifetime` field.

Finally, the `root` field contains the root value of the log tree with
`tree_size` leaves.

## Auditor Tree Head Signature

In deployment scenarios where a Third-Party Auditor is present, the auditor's
view of the Transparency Log is presented to users with an `AuditorTreeHead`
structure:

~~~ tls-presentation
struct {
  uint64 timestamp;
  uint64 tree_size;
  opaque signature<V>;
} AuditorTreeHead;
~~~

Users verify an `AuditorTreeHead` with the following steps:

1. If the user advertised a previously observed tree head, verify that the
   `tree_size` of the `AuditorTreeHead` structure in the previous tree head
   (which may be from a different auditor) is greater than or equal to
   `auditor_start_pos` for the current auditor.
2. Verify that the timestamp of the rightmost log entry is greater than or equal
   to `timestamp`, and that the difference between the two is less than or equal
   to `Configuration.max_auditor_lag`.
3. Verify that `tree_size` is less than or equal to that of the `TreeHead`
   provided by the Transparency Log.
4. Verify `signature` as a signature over the `AuditorTreeHeadTBS` structure:

~~~ tls-presentation
struct {
  Configuration config;
  uint64 timestamp;
  uint64 tree_size;
  opaque root[Hash.Nh];
} AuditorTreeHeadTBS;
~~~

The `config` field contains the long-term configuration for the Transparency
Log. The `timestamp` and `tree_size` fields match those of `AuditorTreeHead`.
The `root` field contains the root value of the log tree when it had
`tree_size` leaves.

## Full Tree Head Verification

Tree heads are presented to users on the wire as follows:

~~~ tls-presentation
enum {
  reserved(0),
  same(1),
  updated(2),
  (255)
} FullTreeHeadType;

struct {
  FullTreeHeadType head_type;
  select (FullTreeHead.head_type) {
    case updated:
      TreeHead tree_head;
      select (Configuration.mode) {
        case thirdPartyAuditing:
          AuditorTreeHead auditor_tree_head;
      };
  };
} FullTreeHead;
~~~

The `head_type` field may be set to `same` if the user advertised a previously
observed tree size in their request and the Transparency Log wishes to continue
using this same tree head. Otherwise, `head_type` is set to `updated` and a new,
more recent tree head is provided.

Users verify a `FullTreeHead` with the following steps:

1. If `head_type` is `same`, verify that the user advertised a previously
   observed tree size.
2. If `head_type` is `updated`:
   1. If the user advertised a previously observed tree size, verify that
      `TreeHead.tree_size` is greater than the advertised tree size.
   2. Verify `TreeHead.signature` as a signature over the `TreeHeadTBS`
      structure.
   3. If there is a Third-Party Auditor, verify `auditor_tree_head` as described
      in {{auditor-tree-head-signature}}.
3. Verify that the timestamp of the rightmost log entry is within the bounds set
   by `max_ahead` and `max_behind`, relative to the user's local clock at the
   time the response is received (except as described in
   {{update-view-algorithm}} for a Transparency Log that has undergone an
   immediate migration).

## Update Format

The leaves of the prefix tree contain commitments which open to the value of a
label-version pair, potentially with some additional information depending on
the deployment mode of the Transparency Log. The content of these commitments
is serialized as an `UpdateValue` structure:

~~~ tls-presentation
struct {
  select (Configuration.mode) {
    case thirdPartyManagement:
      opaque signature<V>;
  };
} UpdateSuffix;

struct {
  opaque value<V>;
  UpdateSuffix suffix;
} UpdateValue;
~~~

The `value` field contains the value associated with the label-version pair.

In the event that Third-Party Management is used, the `suffix` field contains a
signature from the Service Operator, using the public key from
`Configuration.leaf_public_key`, over the following structure:

~~~ tls-presentation
struct {
  Configuration config;
  opaque label<V>;
  uint32 version;
  opaque value<V>;
} UpdateTBS;
~~~

The `value` field contains the same contents as `UpdateValue.value`. Users
must successfully verify this signature before consuming `UpdateValue.value`.

## Commitment

Commitments are computed with HMAC {{!RFC2104}} using the hash function
specified by the cipher suite. To produce a new commitment, the application
generates a random `Nc`-byte value called `opening` and computes:

~~~ pseudocode
commitment = HMAC(Kc, CommitmentValue)
~~~

where `Kc` is a string of bytes defined by the cipher suite and
`CommitmentValue` is specified as:

~~~ tls-presentation
struct {
  opaque opening[Nc];
  opaque label<V>;
  uint32 version;
  UpdateValue update;
} CommitmentValue;
~~~

The Transparency Log MAY generate `opening` in a non-random way, such as
deriving it from a secret key, as long as the result is indistinguishable from
random to other participants. The Transparency Log SHOULD ensure that individual
`opening` values can later be deleted in a way where they cannot feasibly be
recovered. This preserves the Transparency Log's ability to delete certain
information in compliance with privacy laws, discussed further in {{ARCH}}.

## Search Keys

Each label-version pair corresponds to a unique search key in the prefix tree.
This search key is the output of executing the search key function, with the
private key corresponding to `Configuration.search_key_public_key` if the
function requires one, on the label-version pair's search key input. The search
key input is the label with each `0x00` byte replaced by the two bytes `0x00
0xFF`, followed by the two bytes `0x00 0x00`, followed by the version encoded as
a 4-byte big-endian integer.

When the search key function is the identity function, this places all versions
of a label next to each other in the prefix tree, and labels that share a prefix
near each other.

## Log Tree

The value of a leaf node in the log tree is computed as the hash, with the
cipher suite hash function, of the following structure:

~~~ tls-presentation
struct {
  uint64 timestamp;
  opaque prefix_tree[Hash.Nh];
} LogEntry;
~~~

The `timestamp` field contains the timestamp that the leaf was created in
milliseconds since the Unix epoch. The `prefix_tree` field contains the updated
root value of the prefix tree after making any desired modifications.

The value of a parent node in the log tree is computed by hashing together the
values of its left and right children:

~~~ pseudocode
parent.value = Hash(hashContent(parent.leftChild) ||
                    hashContent(parent.rightChild))

hashContent(node):
  if node.type == leafNode:
    return 0x00 || node.value
  else if node.type == parentNode:
    return 0x01 || node.value
~~~

where `Hash` denotes the cipher suite hash function.

## Prefix Tree

The value of a leaf node in the prefix tree is computed as the hash, with the
cipher suite hash function, of the following structure:

~~~ tls-presentation
struct {
  opaque search_key<V>;
  opaque commitment[Hash.Nh];
} PrefixLeaf;
~~~

~~~ pseudocode
leaf.value = Hash(0x02 || PrefixLeaf)
~~~

`search_key` contains the search key for the label-version pair and `commitment`
contains the commitment to the corresponding `UpdateValue` structure.

The value of a parent node in the prefix tree is computed as the hash of the
following structure:

~~~ tls-presentation
struct {
  opaque separator<V>;
  opaque left[Hash.Nh];
  opaque right[Hash.Nh];
} PrefixParent;
~~~

~~~ pseudocode
parent.value = Hash(0x03 || PrefixParent)
~~~

`separator` contains the parent's separator, and `left` and `right` contain the
values of the parent's left and right children. The root value of an empty
prefix tree is an all-zero byte string of length `Hash.Nh`.

# Tree Proofs

## Log Tree

In the interest of efficiency, KT combines multiple inclusion proofs and
consistency proofs into a single batch proof. Recalling from the discussion in
{{log-tree}},

- Whenever the Transparency Log serves an inclusion proof for a leaf of the log
  tree, it provides the minimum set of head values from balanced subtrees that
  allows the user to compute the root value when combined with the leaf's value.
- Whenever the Transparency Log serves a consistency proof, the user is expected
  to have retained the head values of the full subtrees of the previous version
  of the log. The Transparency Log provides the minimum set of head values from
  balanced subtrees that allows the user to compute the new root value when
  combined with the retained values.

These two proof types are composed together as such: considering the leaf values
which will be proved included, and any node values the user is understood to
have retained, the Transparency Log provides the minimum set of head values from
balanced subtrees that allows the user to compute the root value when combined
with the leaf and retained values. This proof is encoded as follows:

~~~ tls-presentation
opaque HashValue[Hash.Nh];

struct {
  HashValue elements<V>;
} InclusionProof;
~~~

The content of the `elements` array is in left-to-right order: if a node is
present in the root's left subtree, then its value is listed before the values
of any nodes in the root's right subtree, and so on recursively.

Batching together inclusion and consistency proofs creates an edge case that
requires special care: when a user has requested a consistency proof, and also
requested inclusion proofs for leaves located in one or more of the subtrees
that the user has retained the head of. When this happens, the portion of the
batch proof that shows inclusion for the leaves in these subtrees will itself be
sufficient to recompute the retained head values. This makes the retained values
redundant for the purpose of computing the new root value, which could result in
the retained values being disregarded in a naive implementation. Users
verify that the computed value for the head of any such subtree matches the
retained value to avoid accepting invalid proofs.

## Prefix Tree

A proof from a prefix tree authenticates that a search was done correctly for a
given search key. Such a proof is encoded as:

~~~ tls
enum {
  reserved(0),
  inclusion(1),
  nonInclusionLeaf(2),
  (255)
} PrefixSearchResultType;

struct {
  PrefixSearchResultType result_type;
  select (PrefixSearchResult.result_type) {
    case nonInclusionLeaf:
      PrefixLeaf leaf;
  };
  uint8 depth;
} PrefixSearchResult;

struct {
  opaque value<V>;
} Separator;

struct {
  PrefixSearchResult results<V>;
  Separator separators<V>;
  HashValue elements<V>;
} PrefixProof;
~~~

The `results` field contains the search result for each search key,
provided in the order requested. For `PrefixProof` structures that correspond to
a binary ladder, this means the entries of `results` correspond directly with
the lookups done by the binary ladder. The `result_type` field of each
`PrefixSearchResult` indicates what the terminal node of the search for that
value was:

- `inclusion` for a leaf node matching the requested search key.
- `nonInclusionLeaf` for a leaf node not matching the requested search key. In
  this case, the terminal node is provided since it cannot be inferred.

The `depth` field indicates the depth of the terminal node of the search and is
provided to assist proof verification. The root node of the prefix tree
corresponds to a depth of 0, the root's children correspond to a depth of 1, and
so on recursively.

Each entry in the `results` array conveys the leaf node where a search
terminated. The `separators` array contains the separator of every parent node
on the search paths, in the order that a depth-first, left-to-right traversal
reaches them. The `elements` array contains the value of every subtree that no
search path enters, in left-to-right order: if a node is present in the root's
left subtree, its value is listed before any values from nodes that are in the
root's right subtree, and so on recursively.

Each separator is provided without any prefix that can be inferred from the
separators above it. If a parent node is in the right subtree of one ancestor
and the left subtree of another, then its separator falls between the separators
of the nearest such ancestors, `lo` and `hi` respectively. The separator
therefore starts with the longest common prefix of `lo` and `hi`, and this
prefix is omitted from its entry in `separators`. If a parent node does not have
both types of ancestor, its separator is provided in full.

If the prefix tree is empty, `results`, `separators`, and `elements` are all
empty, no search key is included, and the root value is an all-zero byte string
of length `Hash.Nh`. Otherwise, the proof is verified by computing the root
value of the prefix tree as shown below. For each search key whose result is
`inclusion`, the user already knows the corresponding commitment.

~~~ pseudocode
walk(lookups, depth, lo, hi):    # lo and hi may be unbounded
  if lookups is empty:
    return the next value from elements
  if any lookup in lookups has a result with this depth:
    verify that every lookup in lookups has a result with this depth
    leaf = PrefixLeaf(search key, known commitment) for each inclusion
           result, and the provided PrefixLeaf for each nonInclusionLeaf
           result
    verify that these are all the same PrefixLeaf
    verify that the search key of each nonInclusionLeaf lookup is not
      equal to leaf.search_key
    verify that lo <= leaf.search_key < hi
    return Hash(0x02 || leaf)
  prefix = the longest common prefix of lo and hi, or the empty string if
           either is unbounded
  s = prefix || the next value from separators
  verify that lo < s < hi
  left = walk(lookups whose search key is less than s, depth + 1, lo, s)
  right = walk(lookups whose search key is greater than or equal to s,
               depth + 1, s, hi)
  return Hash(0x03 || PrefixParent(s, left, right))

root = walk(all lookups, 0, unbounded, unbounded)
verify that every value in separators and elements was consumed
~~~

## Combined Tree {#proof-combined-tree}

As users execute the algorithms defined in {{updating-views-of-the-tree}},
{{greatest-version-search}}, {{fixed-version-search}}, {{monitoring-the-tree}},
and {{updating-a-label}}, they inspect a series of log entries. For some of
these, only the timestamp of the log entry is needed. For others, both the
timestamp and a `PrefixProof` from the log entry's prefix tree are needed.

This subsection defines a general structure, called a `CombinedTreeProof`, that
contains the minimum set of timestamps and `PrefixProof` structures that a user
needs for their execution of these algorithms. For the purposes of this
protocol, the user always executes the algorithm to update their view of the
tree as described in {{updating-views-of-the-tree}}, followed immediately by one
or more of the other algorithms.

Proofs are encoded as follows:

~~~ tls
struct {
  uint64 timestamps<V>;
  PrefixProof prefix_proofs<V>;
  HashValue prefix_roots<V>;

  InclusionProof inclusion;
} CombinedTreeProof;
~~~

The `timestamps` field contains the timestamps of specific log entries, and the
`prefix_proofs` field contains search proofs from the prefix trees of specific
log entries. There is no explicit indication as to which log entry each element
corresponds to. Instead, elements are provided in the order that the algorithm
the user is executing would request them: the association between an element and
a log entry is established only by executing the algorithm, and the structure is
not designed to be interpreted independently of doing so.

Users process a `CombinedTreeProof` by executing the algorithms for the
operation at hand, treating the `timestamps` and `prefix_proofs` fields as
queues and maintaining a running association between log entries and the data
consumed from the queues so far:

- The first time an algorithm requires the timestamp of a given log entry, the
  next element of `timestamps` is consumed and remembered as that log entry's
  timestamp. If the timestamp of the same log entry is required again, whether
  by the same algorithm or a later one, the remembered value is reused and
  nothing is consumed. Repeated references are common: for example, the
  timestamps of frontier log entries provided while updating the user's view of
  the tree are required again when identifying the rightmost distinguished log
  entry at the start of a greatest-version search, and the algorithm in
  {{contact-algorithm}} inspects the overlapping direct paths of several
  monitored log entries.
- When the user has advertised a previously observed tree size in their
  request, the timestamps of log entries that the user is expected to have
  retained (those along the frontier of the previously observed tree) are never
  present in `timestamps`; the retained values are used instead.
- Each time an algorithm requires a series of lookups (such as a binary ladder)
  from a log entry's prefix tree, the next element of `prefix_proofs` is
  consumed and evaluated, producing a candidate prefix tree root hash that is
  remembered as belonging to that log entry. If multiple proofs are consumed
  for the same log entry, users verify that they all produce the same
  root hash. If the log entry is one whose data the user retained, users
  verify that the produced root hash matches their retained prefix tree root
  hash for that log entry, due to the fact that the log entry will not be
  covered by `inclusion`.
  - Any time an element of `prefix_proofs` is consumed where the corresponding
    log entry's timestamp is not known, either because it wasn't retained or
    hasn't already been requested by a previous algorithm, the next element of
    `timestamps` is consumed and remembered as belonging to that log entry. This
    is the case even if the algorithm itself does not use the timestamp, because
    a log entry's timestamp is needed to compute its leaf value.

The subsections below state, for each algorithm, which timestamps and which
`PrefixProof` structures are provided. The contents of the remaining two fields
are not specified per-algorithm because they are fully determined by the
association established above:

- The elements of the `prefix_roots` field are, in left-to-right order, the
  prefix tree root hashes of the log entries that have an associated timestamp
  from `timestamps` but no associated prefix tree root hash from
  `prefix_proofs`. Combined with its timestamp, this allows the user to compute
  each such log entry's leaf value.
- The `inclusion` field contains the minimum set of node values from the log
  tree that would allow a user to compute:

  - The root value of the log tree, and
  - If an `AuditorTreeHead` was provided by the Transparency Log, the root
    value of the log tree when it had `AuditorTreeHead.tree_size` leaves,

  from the following:

  - The values of all leaf nodes whose timestamp was provided in `timestamps`,
    and
  - If the user advertised a previously observed tree size in their request,
    any intermediate node values the user is expected to have retained.

Note that this is the case even when an algorithm's subsection lists no
additional timestamps: for example, a greatest-version search performed by a
returning user typically results in a non-empty `prefix_roots` field (covering
frontier log entries whose timestamps were provided while updating the user's
view of the tree, but from which the search did not require a binary ladder)
and a non-empty `inclusion` field.

Users processing a `CombinedTreeProof` verify that the `timestamps`,
`prefix_proofs`, and `prefix_roots` fields contain exactly the expected number
of entries -- no more and no less. Additionally, users verify that the
timestamps explicitly included in `timestamps`, along with any retained
timestamps, represent a monotonic series. That is, users verify that any given
timestamp is greater than or equal to all observed timestamps to its left.

The Transparency Log can construct a `CombinedTreeProof` by executing exactly
the same algorithms as the user, appending each timestamp or search proof to
the structure the first time it would be requested, rather than consuming it.
This guarantees that the prover and the verifier agree on the contents and
order of every field. This strategy, along with a worked example showing the
exact contents of a `CombinedTreeProof` for a greatest-version search, is
discussed further in {{appendix-combined-tree}}.

### Updating View

For a user to update their view of the tree, the following is provided:

- If the user has not previously observed a tree head, the timestamp of each log
  entry along the frontier.
- If the user has previously observed a tree head, the timestamp of each log
  entry from the list computed in {{update-view-algorithm}}.

### Greatest-Version Search

For a user to search the combined tree for the greatest version of a label, the
following is provided:

- From each log entry along the frontier, starting from the log entry identified
  in {{gv-algorithm}}, a `PrefixProof` corresponding to a search binary ladder.

Note that the frontier log entry timestamps are either already provided as part
of updating the user's view of the tree, or are expected to have been retained
by the user, and no additional timestamps are necessary to identify the starting
log entry.

### Fixed-Version Search

For a user to search the combined tree for a specific version of a label, the
following is provided:

- For each log entry touched by the algorithm in {{fv-algorithm}}:
  - The log entry's timestamp.
  - If the log entry is not expired, then a `PrefixProof` corresponding to a
    search binary ladder in the log entry's prefix tree.
- If step 6.3 is reached, a second `PrefixProof` from the identified log entry
  specifically looking up the target version.

### Contact Monitoring

For a user to monitor a label in the combined tree, the following is provided:

- For each entry in the user's monitoring map, from rightmost to leftmost log
  entry:
  - The timestamp of each log entry on the path from the root to the parent of
    the log entry in the user's monitoring map, stopping if a non-distinguished
    log entry is established.
  - From each log entry in the list computed in {{contact-algorithm}}, a
    `PrefixProof` corresponding to a monitoring binary ladder.

### Owner Initialization

For a label owner to initialize their state to begin monitoring a label, the
following is provided:

- The timestamp of each log entry on the path from the root to the user's
  requested starting position, if one was provided.
- For each log entry in the list computed in {{owner-init-algorithm}}, a
  `PrefixProof` corresponding to a search binary ladder.

The timestamps are provided to allow both the client and server to verify the
precondition that the user's requested starting position is unexpired and
distinguished. If no starting position was provided, nothing is provided beyond
the output of updating the user's view of the tree.

### Owner Monitoring

For a label owner to perform regular monitoring, the following is provided:

- The timestamp for each log entry that causes the algorithm in
  {{owner-monitor-algorithm}} to recurse either left or right.
- For each log entry that reaches step 5 of the algorithm in
  {{owner-monitor-algorithm}}, a `PrefixProof` corresponding to a search binary
  ladder.

### Updating a Label

For a label owner to verify that some new versions of a label have been
correctly inserted, the following is provided:

- The timestamp of each log entry on the path from the root to the parent of the
  rightmost log entry of the previous tree, stopping if a non-distinguished log
  entry is established.
- The timestamp of each log entry on the path from the root to the parent of the
  log entry where the new versions were inserted, stopping if a
  non-distinguished log entry is established.
- Any `PrefixProof` structures that may be required by steps 2.2, 3, or 4 of the
  algorithm in {{update-algorithm}}.

### Walking Distinguished Heads

For a user to walk the most recent distinguished log entries, the following is
provided:

- The timestamp of each log entry that reaches step 2 of the algorithm in
  {{distinguished-algorithm}}.


# User Operations

The basic user operations are organized as a request-response protocol between a
user and the Transparency Log.

Users retain the most recent `TreeHead` and `AuditorTreeHead` they've
successfully verified as part of any query response, and populate the `last`
field of any subsequent query request with the `tree_size` of the last
`TreeHead`. This ensures that all operations performed by the user return
consistent results.

A query response MUST NOT modify the user's state until and unless it
has been fully verified.

## Search

Users initiate a Search operation by submitting a `SearchRequest` to the
Transparency Log containing the label that they wish to search for. Users can
optionally specify a version of the label that they'd like to receive, if not
the greatest one.

~~~ tls-presentation
struct {
  optional<uint64> last;

  opaque label<V>;
  optional<uint32> version;
} SearchRequest;
~~~

In turn, the Transparency Log responds with a `SearchResponse` structure:

~~~ tls-presentation
struct {
  opaque proof[Np];
  optional<HashValue> commitment;
} BinaryLadderStep;

struct {
  FullTreeHead full_tree_head;

  select (SearchRequest.version) {
    case absent:
      uint32 version;
  };
  opaque opening[Nc];
  UpdateValue value;

  BinaryLadderStep binary_ladder<V>;
  CombinedTreeProof search;
} SearchResponse;
~~~

If no target version was specified in `SearchRequest.version` for a
fixed-version search, the greatest version of the label is provided in
`SearchResponse.version`.

Each `BinaryLadderStep` structure contains information related to one version of
the label in the binary ladder for the target version, listed in the same order
that the versions are output by the algorithm in {{binary-ladder}}. The `proof`
field contains the search key proof. The `commitment` field contains the
commitment to the label's value at that version. The `commitment` field is
omitted only for versions of the label that don't exist and for the target
version of the label. The commitment to the target version is computed directly
from `opening` and `value`.

The `search` field contains the output of updating the user's view of the tree
to match `TreeHead.tree_size` followed by either a fixed-version or
greatest-version search for the requested label.

Users verify a `SearchResponse` by following these steps:

1. Verify `value` as described in {{update-format}}.
2. Verify that the expected number of entries is present in `binary_ladder` and
   that no commitment value is provided for the target version.
3. Compute the search key for each version of the label from the proofs in
   `binary_ladder`. Compute the commitment to the value of the target version
   with `opening` and `value`.
4. For each commitment provided in `binary_ladder` or computed in step 3,
   verify that it matches any commitment previously retained for the same
   label-version pair.
5. If `SearchRequest.version` is absent, verify the proof in `search` as
   described in {{gv-algorithm}}. Otherwise, verify the proof in `search` as
   described in {{fv-algorithm}}.
6. Compute a candidate root value for the tree from the proof in
   `search.inclusion` and any previously retained full subtrees of the log tree.
7. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.

Note that this document doesn't define a way to encode a negative result (for a
missing label or version) in a `SearchResponse`. This functionality was omitted
due to its low expected utility. Unless a client has adopted a documented
protocol for encoding negative search results, clients MUST consider any
`SearchResponse` with a negative result as invalid and having failed validation.

## Contact Monitor

If the Transparency Log is deployed in Contact Monitoring mode, users that
looked up a label initiate a Contact Monitoring operation by submitting a
`ContactMonitorRequest` to the Transparency Log containing information about the
label they wish to monitor.

~~~ tls-presentation
struct {
  uint64 position;
  uint32 version;
} MonitorMapEntry;

struct {
  optional<uint64> last;

  opaque label<V>;
  MonitorMapEntry entries<V>;
} ContactMonitorRequest;
~~~

The Transparency Log verifies that each `MonitorMapEntry` in `entries` is sorted
in ascending order by `position`, that no `position` or `version` is duplicate,
and that `position` identifies either the first log entry to contain the
associated version of the label or a log entry on its direct path. In turn,
the Transparency Log responds with a `ContactMonitorResponse` structure:

~~~ tls-presentation
struct {
  FullTreeHead full_tree_head;
  CombinedTreeProof monitor;
} ContactMonitorResponse;
~~~

The `monitor` field contains the output of updating the user's view of the tree
to match `TreeHead.tree_size` followed by executing the algorithm in
{{contact-algorithm}}. Users verify a `ContactMonitorResponse` by following
these steps:

1. Verify the proof in `monitor` as described in {{contact-algorithm}}.
2. Compute a candidate root value for the tree from the proof in
   `monitor.inclusion` and any previously retained full subtrees of the log
   tree.
3. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.

While access control decisions generally belong solely to the application, users
of a Transparency Log deployed in Contact Monitoring mode must be able to
monitor versions of a label they previously looked up, even if they would no
longer be allowed to make the same query. One simple way for a user to prove
that they were previously allowed to look up a particular version of a label
would be for them to provide the corresponding commitment opening.

As discussed in {{monitoring-the-tree}}, users of a Transparency Log deployed
with a Third-Party Auditor or Third-Party Manager may also choose to perform
this monitoring, to detect collusion between the Service Operator and the Third
Party ({{Section 4 of ARCH}} describes this as enabling a client-side "Contact
Monitoring mode"). A Transparency Log deployed in one of these modes that wishes
to support such users accepts `ContactMonitorRequest` structures in the same way
as a Transparency Log deployed in Contact Monitoring mode, and the same
constraint on access control applies.

## Owner Initialization

Users that wish to initialize their owner state for a label submit an
`OwnerInitRequest` to the Transparency Log containing the label they wish to
take ownership of and their desired starting log entry.

~~~ tls-presentation
struct {
  optional<uint64> last;

  opaque label<V>;
  optional<uint64> start;
} OwnerInitRequest;
~~~

If `start` is absent, the user wishes to own the label from the start of the
log's existence, and the Transparency Log verifies that the leftmost
distinguished log entry is unexpired. If `start` is present, the Transparency
Log verifies that it identifies a log entry that is unexpired and distinguished.
In turn, the Transparency Log responds with an `OwnerInitResponse` structure:

~~~ tls-presentation
struct {
  FullTreeHead full_tree_head;

  uint32 greatest_versions<V>;
  BinaryLadderStep binary_ladder<V>;
  CombinedTreeProof init;
} OwnerInitResponse;
~~~

The `greatest_versions` field contains the greatest version of the label that
exists in each log entry computed in step 1 of the algorithm in
{{owner-init-algorithm}}, ending at the first log entry where the label doesn't
exist.

The `binary_ladder` field contains one entry for each version computed in step 3
of the algorithm in {{owner-init-algorithm}}, in ascending order by version. If
a version of the label exists as of the starting position, the commitment to the
label's value at that version is provided in the `commitment` field of the
`BinaryLadderStep`.

The `init` field contains the output of updating the user's view of the tree to
match `TreeHead.tree_size` followed by executing the algorithm in
{{owner-init-algorithm}}.

Users verify an `OwnerInitResponse` by following these steps:

1. Verify that the number of entries in `greatest_versions` is less than or
   equal to the number of log entries in the computed list, and that
   `greatest_versions` is in descending order.
2. Verify that the expected number of entries is present in `binary_ladder` and
   that a commitment is provided for each version in `greatest_versions`. (Note
   that the existence of a version does not require the existence of all lesser
   versions.) Compute the search key for each version of the label from the
   proofs in `binary_ladder`.
3. Verify the proof in `init` as described in {{owner-init-algorithm}}.
4. Compute a candidate root value for the tree from the proof in
   `init.inclusion` and any previously retained full subtrees of the log tree.
5. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.

Note that if `start` was absent in the request, the response `greatest_versions`
will be empty and `binary_ladder` will contain only the search key proof for
version zero (with no commitment). All versions of the label are processed by the user
through the algorithm in {{updating-a-label}}.

## Owner Monitoring {#owner-monitor-operation}

Users that wish to monitor a label they own submit an `OwnerMonitorRequest` to
the Transparency Log containing the label they wish to monitor and their current
monitoring state.

~~~ tls-presentation
struct {
  optional<uint64> last;

  opaque label<V>;
  MonitorMapEntry entries<V>;
  optional<uint64> start;
  optional<uint32> greatest_version;
} OwnerMonitorRequest;
~~~

These fields are populated from the label owner's state, described in
{{owner-state}}. The `entries` list contains the label owner's contact
monitoring map, which tracks versions of the label that have not yet been proven
to be included in a distinguished log entry. The `start` field contains the
label owner's starting position: the rightmost distinguished log entry that the
label owner has verified as correct, or absent if the label owner hasn't
verified any log entry and wishes to start monitoring from the leftmost
distinguished log entry that exists. The `greatest_version` field contains the
greatest version of the label that the label owner is aware of, if any.

The Transparency Log verifies an `OwnerMonitorRequest` by following these steps:

1. Verify that each `MonitorMapEntry` in `entries` is sorted in ascending order
   by `position`, that no `position` or `version` is duplicate, and that
   `position` identifies either the first log entry to contain the associated
   version of the label or a log entry on its direct path.
2. Verify that `start` is either absent, or less than the size of the tree.
3. Verify that `greatest_version` is either absent, or less than or equal to the
   greatest version of the label. Verify that, if `start` is present and some
   version of the label existed at `start`, `greatest_version` is present
   and greater than or equal to that version.

In turn, the Transparency Log responds with an `OwnerMonitorResponse` structure:

~~~ tls-presentation
struct {
  uint64 position;
  uint32 version;
} VersionHint;

struct {
  FullTreeHead full_tree_head;
  CombinedTreeProof monitor;
  select (Configuration.mode) {
    case thirdPartyManagement:
      optional<VersionHint> hint;
  };
} OwnerMonitorResponse;
~~~

The `monitor` field contains the output of updating the user's view of the tree
to match `TreeHead.tree_size`, followed by executing the algorithm in
{{contact-algorithm}}, followed by executing the algorithm in
{{owner-monitor-algorithm}}. Users verify an `OwnerMonitorResponse` by
following these steps:

1. Verify the proof in `monitor` as described in {{contact-algorithm}} and
   {{owner-monitor-algorithm}}.
2. Compute a candidate root value for the tree from the proof in
   `monitor.inclusion` and any previously retained full subtrees of the log
   tree.
3. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.
4. If a Third-Party Manager is present, label owners retain at most one
   **version hint**, taken from the `hint` field of an `OwnerMonitorResponse`,
   and update it by following these steps:

   1. If the label owner has a version hint and the version hint's position is
      less than or equal to the label owner's starting position (as updated in
      step 1), verify that the greatest version of the label that the label
      owner is aware of is at least the version hint's version. If so, discard
      the version hint.

   2. If `hint` is present, the label owner doesn't have a version hint, and
      `hint.position` is less than or equal to the label owner's starting
      position, verify that the greatest version of the label that the label
      owner is aware of is at least `hint.version`.

   3. If `hint` is present, the label owner doesn't have a version hint, and
      `hint.position` is greater than the label owner's starting position,
      retain `hint` as the version hint.

   If the above verification fails, this may be evidence that the Manager has
   misbehaved by prematurely removing label-version pairs from the log before
   the label owner has had an opportunity to observe them.

Users that previously owned a label continue to submit `OwnerMonitorRequest`
structures as usual to complete their monitoring of it, as described in
{{owner-termination}}. For such users, the Transparency Log stops executing the
algorithm in {{owner-monitor-algorithm}} at the user's ending position, and
rejects any subsequent `OwnerMonitorRequest` from the user where `start` is the
ending position.

## Updating a Label

Users that wish to create one or more new versions of a label they own submit an
`UpdateRequest` to the Transparency Log containing the label and the new values
to store.

~~~ tls-presentation
struct {
  opaque value<V>;
} LabelValue;

struct {
  optional<uint64> last;

  opaque label<V>;
  optional<uint32> greatest_version;
  LabelValue values<V>;
} UpdateRequest;
~~~

The `greatest_version` field contains the greatest version of the label that the
user is aware of, if any. The `values` field contains the values for the new
versions of the label that the user would like to create. The `values` field MAY
be empty to indicate that the user only wishes to be informed of
already-existing versions of the label greater than `greatest_version`, rather
than create any new ones.

If `greatest_version` is less than the current greatest version of the label,
`values` is disregarded and the Transparency Log responds with an
`UpdateResponse` structure for the already-existing version `greatest_version+1`
and any subsequent versions that were created in the same log entry.

If `greatest_version` matches the current greatest version of the label and
`values` is non-empty, the Transparency Log inserts the new versions of the
label into the prefix tree, sequences a new log entry, and responds with an
`UpdateResponse` structure. Version counters are assigned sequentially and in
the same order as given in `values`.

If `greatest_version` matches the current greatest version of the label and
`values` is empty, or if `greatest_version` is greater than the current greatest
version of the label, the Transparency Log rejects the request.

The `UpdateResponse` structure is defined as:

~~~ tls-presentation
struct {
  opaque opening[Nc];
  UpdateSuffix suffix;
} UpdateInfo;

struct {
  FullTreeHead full_tree_head;

  uint64 position;
  LabelValue values<V>;
  UpdateInfo info<V>;

  BinaryLadderStep binary_ladder<V>;
  CombinedTreeProof update;
} UpdateResponse;
~~~

The `position` field contains the index of the log entry where the new versions
of the label were inserted. This may or may not be the rightmost log entry.

If `greatest_version` was less than the current greatest version of the label,
`UpdateResponse.values` contains the values of all of the subsequent versions of
the label that were created in the log entry `position`, in ascending order by
version. If `UpdateResponse.values` is non-empty, this indicates that
`UpdateRequest.values` was disregarded by the Transparency Log. Conversely, if
`UpdateResponse.values` is empty, this indicates that all of the new versions of
the label in `UpdateRequest.values` were successfully created and no versions of
the label other than those in `UpdateRequest.values` were created in the log
entry `position`.

The `info` field contains an `UpdateInfo` for each new version of the label
created in the log entry `position`. The entries of `info` correspond
to the entries of `UpdateResponse.values` if it is non-empty, and to the entries
of `UpdateRequest.values` otherwise.

The `opening` field of an `UpdateInfo` structure contains the commitment opening
that was chosen for the version of the label and, if in Third-Party Management
mode, the `suffix` field contains the Service Operator's signature over the new
value.

The `binary_ladder` field contains search key proofs for the versions specified
in {{update-algorithm}} in ascending order by version. If a version of a label
exists and is less than the user's advertised `greatest_version`, the commitment
to the label's value at that version is provided in the `commitment` field of
the `BinaryLadderStep`.

The `update` field contains the output of updating the user's view of the tree
to match `TreeHead.tree_size`, followed by executing the algorithm in
{{update-algorithm}}. Users verify an `UpdateResponse` by following these steps:

1. Verify that `position` is to the right of where the previous greatest version
   of the label was inserted. If this is the first version inserted since the
   user became the label owner, verify that `position` is to the right of the
   starting position chosen in {{owner-init-algorithm}}.
2. If `UpdateResponse.values` is non-empty, verify that the length of `info` is
   equal to that of `UpdateResponse.values`. Otherwise, verify that the length
   of `info` is equal to that of `UpdateRequest.values`. Regardless, verify that
   `info` is non-empty.
3. If a Third-Party Manager is present, verify that the signatures provided in
   each element of `info` are valid.
4. Verify that the expected number of entries is present in `binary_ladder`,
   that all of the proofs properly evaluate into a search key, and that no
   commitment is provided for any version greater than `greatest_version`.
5. Verify the proof in `update` as described in {{update-algorithm}}.
6. Compute a candidate root value for the tree from the proof in
   `update.inclusion` and any previously retained full subtrees of the log tree.
7. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.

The Transparency Log MAY provide multiple `UpdateResponse` structures in
response to a single `UpdateRequest`, each corresponding to a subsequent
`position` where more new versions of the label were inserted. These
`UpdateResponse` structures are processed by clients serially as if an
`UpdateRequest` with the following parameters had been sent:

- `last` set to the tree size of the previously processed `UpdateResponse`
- `label` set to the same value as the previous `UpdateRequest`
- `greatest_version` incremented to cover the versions created by the previously
  processed `UpdateResponse`
- `values` remains unchanged until the first `UpdateResponse` with an empty
  `values` field is received, and is empty from then on.

## Walking Distinguished Heads

Users that wish to walk the recently issued distinguished log entries submit a
`DistinguishedRequest` to the Transparency Log, optionally containing their
requested stopping position.

~~~ tls-presentation
struct {
  optional<uint64> last;
  optional<uint64> stop;
} DistinguishedRequest;
~~~

Users MUST ensure that, if the `DistinguishedRequest` is being sent over an
anonymous channel, the values chosen for the `last` and `stop` fields are
uncorrelated with the values used for requests over an authenticated channel.

The Transparency Log responds with a `DistinguishedResponse` structure:

~~~ tls-presentation
struct {
  FullTreeHead full_tree_head;
  CombinedTreeProof distinguished;
} DistinguishedResponse;
~~~

Users verify a `DistinguishedResponse` by following these steps:

1. Verify the proof in `distinguished` as described in
   {{distinguished-algorithm}}.
2. Compute a candidate root value for the tree from the proof in
   `distinguished.inclusion` and any previously retained full subtrees of the
   log tree.
3. With the candidate root value for the tree, verify `FullTreeHead` as
   described in {{full-tree-head-verification}}.


# Third Parties

Third-Party Management and Third-Party Auditing are two deployment modes that
require the Transparency Log to delegate part of its operation to a third party.
Users are able to run more efficiently as long as they can assume that the
Transparency Log and the Third Party won't collude to trick them into accepting
malicious results.

## Management

With the Third-Party Management deployment mode, a third party is responsible
for the majority of the work of storing and operating the Transparency Log. The
Service Operator serves only to enforce access control, authorize the addition
of new versions of labels, and detect the creation of forks by the Third-Party
Manager. Crucially, the Service Operator is trusted to ensure that only one
value for each version of a label is authorized.

As part of its job of storing and operating the Transparency Log, the Manager
may remove label-version pairs from the prefix tree or allow the Service
Operator to request the removal of label-version pairs from the prefix tree.
However, the Manager MUST ensure that any given version of a label is present in
at least one distinguished log entry before it is removed.

All user queries specified in {{user-operations}} are initially sent by users
directly to the Service Operator and are forwarded to the Third-Party Manager if
they pass access control, potentially after some minor processing discussed
below. The response received back from the Manager is passed back to the user,
after some further minor processing.

Internally, the Service Operator stores the following for each label:

1. The **confirmed version**: the greatest version of the label whose addition
   to the prefix tree has been confirmed by the Manager, along with the
   **confirmed position**: the position of the log entry where the confirmed
   version was created.
2. The **pending batch**: a hash of the values of new versions of the label that
   the Service Operator has signed, but whose addition to the log has not yet
   been confirmed.

Both are initially absent. An absent confirmed version is considered less than
every version.

New versions of a label are created in two steps. First, the Service Operator
forwards the user's `UpdateRequest` to the Manager, and the Manager confirms
whether it will accept the request in a `ManagerConfirmation` message. If it
does, the Service Operator signs each version individually and provides the
signatures to the Manager in a `ManagerFinalizeRequest`. The Manager adds the
new versions to the prefix tree and responds with an `UpdateResponse`. The
Manager only adds the new versions of the label to the tree once it has both
their values and the Service Operator's signatures over them. This two-step
submission process allows a Manager to decline to create new versions of a
label, for example due to their content or size, without the Service Operator
having already signed them.

More specifically, when the Service Operator receives an `UpdateRequest`, it
processes it by following these steps:

1. If the label has a pending batch, resolve it by following these steps:

   1. Send the Manager a `ManagerPendingRequest` for the label. The Manager
      responds with a `ManagerPendingResponse` containing the values from the
      last `UpdateRequest` for the label that it responded to with a
      `ManagerConfirmation`. These values may still be pending if the Manager
      never received the corresponding `ManagerFinalizeRequest`, or they may
      have already been added to the log if the `ManagerFinalizeRequest` was
      received by the Manager but the `UpdateResponse` was not received by the
      Service Operator.

      ~~~ tls-presentation
      struct {
        opaque label<V>;
      } ManagerPendingRequest;

      struct {
        LabelValue values<V>;
      } ManagerPendingResponse;
      ~~~

   2. Verify that the hash of `ManagerPendingResponse.values`, computed with the
      cipher suite hash function, matches the pending batch. If so, sign the
      values as described in {{update-format}}, using the version counters that
      follow the confirmed version in order, and provide the signatures to the
      Manager with a `ManagerFinalizeRequest`, defined in step 3. As in step 3,
      the Manager responds with an `UpdateResponse`.

      If the values have already been added to the log, the Manager doesn't add
      them again, and its `UpdateResponse` instead refers to the log entry where
      they were first added. In either case, the Manager constructs the
      `UpdateResponse` as if `UpdateRequest.last` was absent.

   3. Process the `UpdateResponse` as in step 4. Don't return the response to
      the user; continue to step 2.

   If any of these steps fails, an error is returned to the user. If the failure
   is for any reason other than a temporary communication or service outage,
   this may be evidence of Manager misbehavior.

2. If `UpdateRequest.greatest_version` is less than the confirmed version or if
   `values` is empty, forward the request to the Manager and return the
   Manager's response to the user unchanged.

3. Otherwise, forward the request to the Manager. The Manager confirms that it
   will accept the request by responding with a `ManagerConfirmation`:

   ~~~ tls-presentation
   struct {} ManagerConfirmation;
   ~~~

   If the Manager rejects the request or doesn't respond, return a failure to
   the user. Otherwise, store the hash of `values`, computed with the cipher
   suite hash function, as the label's pending batch. Then sign each value as
   described in {{update-format}}, using the version counters that follow the
   confirmed version in order, and provide the signatures to the Manager in a
   `ManagerFinalizeRequest`:

   ~~~ tls-presentation
   struct {
     UpdateSuffix suffixes<V>;
   } ManagerFinalizeRequest;
   ~~~

   The `suffixes` field contains the signature for each new value in the same
   order as `values`. The Manager responds with an `UpdateResponse`
   corresponding the original `UpdateRequest`. If the Manager doesn't respond,
   return a failure to the user and leave the pending batch in place.

4. Upon receiving an `UpdateResponse` from the Manager, verify that
   `UpdateResponse.position` is less than the tree size that
   `UpdateResponse.full_tree_head` corresponds to. Set the confirmed version to
   the greatest of the new versions, set the confirmed position to
   `UpdateResponse.position`, and clear the pending batch. Finally, return the
   `UpdateResponse` to the user.

Before responding with `ManagerConfirmation` to any `UpdateRequest`, the Manager
MUST perform any validation on the `UpdateRequest` that could result in the
request being rejected. Afterwards, the Manager may fail temporarily, for
example by being unavailable, but if it receives the corresponding
`ManagerFinalizeRequest`, it MUST add the new versions of the label to the log.
The Manager retains the `UpdateRequest` until either the corresponding
`ManagerFinalizeRequest` is received, or another `UpdateRequest` for the same
label is received, indicating that the previous `UpdateRequest` was abandoned.

When the Service Operator receives an `OwnerMonitorRequest` from a user, it
forwards it to the Manager unchanged. When it receives the
`OwnerMonitorResponse` back from the Manager, it sets `hint` to be the label's
confirmed version and confirmed position, or leaves it absent if the label has
no confirmed version, before returning the response to the user. If the user's
ownership of the label has been terminated, the Service Operator instead uses
the confirmed version and confirmed position as they were at the user's ending
position.

When the Service Operator receives a `SearchRequest`, it rejects the request if
`SearchRequest.version` is present and greater than the confirmed version for
the label. Otherwise, it forwards the request to the Manager unchanged. It
rejects the Manager's `SearchResponse` if `SearchResponse.version` is present
and greater than the confirmed version, and otherwise returns it to the user
unchanged. As a result, every version of a label that could be provided in
response to a `SearchRequest` is less than or equal to the confirmed version.

All other requests and responses are forwarded unchanged.

## Auditing

With the Third-Party Auditing deployment mode, the Service Operator obtains
signatures from a Third-Party Auditor attesting to the fact that the
Service Operator is constructing the tree correctly. These signatures are
provided to users along with the responses to their queries.

For each new log entry that the Service Operator adds to the log, it produces a
corresponding `AuditorUpdate` structure and sends this to the Third-Party
Auditor. The auditor must receive and successfully verify an `AuditorUpdate`
structure for a log entry before providing the Service Operator with an
`AuditorTreeHead` structure whose `tree_size` field would include that log
entry.

~~~ tls-presentation
struct {
  uint64 timestamp;

  PrefixLeaf added<V>;
  PrefixLeaf removed<V>;
  PrefixLeaf leaves<V>;

  PrefixProof proof;

  uint8 depths<V>;
  Separator separators<V>;
} AuditorUpdate;
~~~

The `timestamp` field contains the timestamp of the corresponding log entry. The
`added` field contains a `PrefixLeaf` structure for each leaf that was added to
the prefix tree in the corresponding log entry. The `removed` field contains a
`PrefixLeaf` structure for each leaf that was removed from the prefix tree. The
`leaves` field contains a `PrefixLeaf` structure for each leaf that this log
entry leaves unchanged, but whose search path the Transparency Log expands so
that it can rebalance the nodes along it.

The new prefix tree is described relative to `proof`. The *units* of `proof`
are its leaves and the subtrees whose values are given in `proof.elements`, in
left-to-right order. Each subtree whose value is given in `proof.elements` has
the interval of search keys implied by the separators above it. After the
leaves in `removed` are dropped and the leaves in `added` are inserted in order,
the units are exactly the leaves and unmodified subtrees of the new prefix tree.
The `depths` field contains the depth of each unit in the new prefix tree, in
left-to-right order. The `separators` field contains the separator between each
pair of adjacent units, in left-to-right order. Unlike in `proof`, these
separators are always provided in full.

The `proof` field contains a batch lookup proof in the previous log entry's
prefix tree for all search keys referenced by `added`, `removed`, or `leaves`.
The `proof.results` field contains the search result for each element of `added`
in the order provided, followed by the search result for each element of
`removed` in the order provided, and finally the search result for each element
of `leaves` in the order provided.

An auditor processes a single `AuditorUpdate` by following these steps:

1. Verify that `timestamp` is greater than or equal to the timestamp of the
   previous log entry.
2. Verify that the elements of `added` are sorted in ascending order by
   `search_key` and that the same `search_key` is not present twice. Verify the
   same in `removed`. Note that a search key in `added` is also allowed to be in
   `removed`. Verify that the elements of `leaves` are sorted in ascending order
   by `search_key`, that the same `search_key` is not present twice, and that no
   `search_key` in `leaves` is also in `added` or `removed`.
3. For each element of `added` where the same search key is not in `removed`,
   verify that `proof` is empty or that the `PrefixSearchResult` provided in
   `proof` has a `result_type` of `nonInclusionLeaf`.
4. Verify that the `PrefixSearchResult` provided in `proof` for each element of
   `removed` and `leaves` has a `result_type` of `inclusion`.
5. For each element of `removed`, verify that, with the addition of the new log
   entry, the prefix tree leaf was published in at least one
   distinguished log entry before removal.
6. With `proof` and the `PrefixLeaf` structures in `removed` and `leaves`,
   compute the root value of the previous log entry's prefix tree. Verify that
   this matches the auditor's state.
7. Compute the units of `proof`. Remove each leaf in `removed`, then insert
   each leaf in `added` in order. The search for each search key in `added`
   terminated at a leaf, so it never falls inside the interval of a subtree
   whose value is given in `proof.elements`. Compute the new root value of the
   prefix tree as shown below. Compute the new root value of the log tree after
   adding a leaf with the specified `timestamp` and prefix tree root value.
8. Optionally, provide an `AuditorTreeHead` to the Service Operator where
   `AuditorTreeHead.timestamp` is set to `timestamp` and
   `AuditorTreeHead.tree_size` is set to the new size of the log tree after the
   addition of the new leaf. The signature is computed with the log tree root
   value computed in the previous step.

The new root value of the prefix tree is computed from the units, `depths`, and
`separators` as follows:

~~~ pseudocode
if there are no units:
  verify that depths and separators are empty
  return an all-zero byte string of length Hash.Nh
verify that len(depths) == len(units)
verify that len(separators) == len(units) - 1

for i in 0 .. len(separators) - 1:
  s, left, right = separators[i], units[i], units[i + 1]
  if left is a leaf:
    verify that left.search_key < s
  else:
    verify that left's interval has an upper bound hi, and that hi <= s
  if right is a leaf:
    verify that s <= right.search_key
  else:
    verify that right's interval has a lower bound lo, and that s <= lo

stack = []    # entries are (depth, value, index of last unit)
for i in 0 .. len(units) - 1:
  d, v = depths[i], the value of units[i]
  while stack is not empty and the top entry of stack has depth d:
    verify that d > 0
    (_, left, last) = pop the top entry of stack
    v = Hash(0x03 || PrefixParent(separators[last], left, v))
    d = d - 1
  push (d, v, i) onto stack

verify that stack contains exactly one entry, and that its depth is 0
return the value of that entry
~~~

Checking each separator against the units on either side of it prevents the
Transparency Log from making a leaf unreachable by searches without listing it
in `removed`, which would allow it to avoid the check in step 5.

Rebalancing the prefix tree after an insertion only modifies nodes on the
search path of the inserted search key and their children, which are already
present in `proof`. Removing a leaf may require rebalancing at a node that is
not on the removed search key's search path, or leave a separator that cannot
be checked against the interval of an adjacent subtree. In either case, the
Transparency Log adds a leaf from the affected subtree to `leaves`. A
Transparency Log can construct an `AuditorUpdate` by performing the checks
above itself and, whenever one fails, adding such a leaf to `leaves` and trying
again.


# Cipher Suite Definitions

This section defines the cipher suites that are initially registered in
{{kt-cipher-suites}}.

## Low-Entropy Label

The cipher suites in this section are suitable for applications where labels are
private, including when labels may be easy to guess. The search key function is
a VRF, which prevents outside parties from checking whether a search key
corresponds to a given label.

KT_128_SHA256_MLDSA44_P256 is as follows:

- The hash algorithm is SHA-256, as defined in {{SHS}}.
  - `Hash.Nh` is 32.
- The signature algorithm is ML-DSA as defined in
  {{!MLDSA=DOI.10.6028/NIST.FIPS.204}}, with the parameter set ML-DSA-44. The
  context string is empty and the pre-hash variant is not used. Public key and
  signature encodings are as defined in {{MLDSA}}.
- The search key function is ECVRF-P256-SHA256-TAI as defined in {{!RFC9381}}.
  The search key is the VRF output `beta_string` and the search key proof is the
  VRF proof `pi_string`. Proofs are verified with `validate_key` set to TRUE.
  Public keys are encoded as a compressed point as defined in Section 2.3.3 of
  {{SEC1}}.
  - `Np` is 81.
- `Nc` is 16.
- `Kc` is the byte sequence equal to the hex-encoded string
  `d821f8790d97709796b4d7903357c3f5`.

KT_128_SHA256_MLDSA44_Ed25519 is the same as KT_128_SHA256_MLDSA44_P256, except
that:

- The search key function is ECVRF-EDWARDS25519-SHA512-TAI as defined in
  {{!RFC9381}}. The search key is the first 32 bytes of the VRF output
  `beta_string` and the search key proof is the VRF proof `pi_string`. Proofs
  are verified with `validate_key` set to TRUE. Public keys are encoded as
  defined in {{Section 5.1.2 of !RFC8032}}.
  - `Np` is 80.

While signatures in these cipher suites are intended to be secure against an
attacker with a quantum computer, the privacy of labels is not. Such an attacker
can recover the private key of the search key function and use it to test
guesses for the label of any prefix tree leaf it has observed, including leaves
it observed before having access to a quantum computer.

## High-Entropy Label

The cipher suites in this section are only suitable for applications where every
label has enough entropy that guessing it is infeasible, such as when labels are
identifiers containing at least 128 bits of randomness. The search key function
is the cipher suite's hash algorithm, so anyone that knows or guesses a label is
able to compute its search keys and recognize them in the prefix tree.

Outside parties are able to predict the search keys of any labels that they
choose. As such, the Transparency Log needs to actively balance the prefix tree
as described in {{prefix-tree}}.

KT_128_SHA256_MLDSA44_HIGH_ENTROPY is the same as KT_128_SHA256_MLDSA44_P256,
except that:

- The search key function is SHA-256, as defined in {{SHS}}.
  - `Np` is 0.

KT_192_SHA384_MLDSA65_HIGH_ENTROPY is the same as
KT_128_SHA256_MLDSA44_HIGH_ENTROPY, except that:

- The hash algorithm is SHA-384, as defined in {{SHS}}.
  - `Hash.Nh` is 48.
- The ML-DSA parameter set is ML-DSA-65.
- The search key function is SHA-384, as defined in {{SHS}}.
- `Nc` is 24.

KT_256_SHA512_MLDSA87_HIGH_ENTROPY is the same as
KT_192_SHA384_MLDSA65_HIGH_ENTROPY, except that:

- The hash algorithm is SHA-512, as defined in {{SHS}}.
  - `Hash.Nh` is 64.
- The ML-DSA parameter set is ML-DSA-87.
- The search key function is SHA-512, as defined in {{SHS}}.
- `Nc` is 32.

## Public Label

The cipher suites in this section provide no privacy for labels and are only
suitable for applications where labels are public.

KT_128_SHA256_MLDSA44_PUBLIC is the same as KT_128_SHA256_MLDSA44_HIGH_ENTROPY,
except that:

- The search key function is the identity function.

KT_192_SHA384_MLDSA65_PUBLIC is the same as KT_192_SHA384_MLDSA65_HIGH_ENTROPY,
except that:

- The search key function is the identity function.

KT_256_SHA512_MLDSA87_PUBLIC is the same as KT_256_SHA512_MLDSA87_HIGH_ENTROPY,
except that:

- The search key function is the identity function.


# Security Considerations

The security properties provided by this protocol are discussed in detail in
{{ARCH}}. Generally speaking, the Key Transparency protocol ensures that all
users of a Transparency Log have a consistent view of the data stored in the
log. Service Operators may still be able to make malicious modifications to
stored data, such as by attaching new public keys to a user's account and
encouraging other users to encrypt to these public keys when messaging the user.
However, since the existence of these new public keys is equally visible to the
user whose account they affect, the user can promptly act to have them removed
from their account or inform contacts out-of-band that their communication may
be compromised.

Key Transparency relies on users coming online regularly to monitor for
unexpected or malicious modifications to their account. Users that go offline
for longer than the log entry maximum lifetime may not detect if the
Transparency Log made malicious modifications to their labels.

Similarly, Key Transparency relies on the ability of users to retain long-term
state regarding their account and past views of the Transparency Log. Users
which are unable to maintain long-term state, or may lose their state, have a
correspondingly limited ability to detect misbehavior by the Service Operator.
In particular, users which are completely stateless will generally gain nothing
by participating in this protocol over simply verifying a signature from the
Service Operator and, if there is one, the Third-Party Auditor or Manager.

Ultimately, ensuring that all users have a consistent view of the Transparency
Log requires that the Service Operator is not able to create and maintain
long-term network partitions between users. As such, users need access to at
least one communication channel (even a very low-bandwidth one) that is
resistant to partitions. The protocol directly provides for a Third-Party
Auditor or Manager, which is trusted to prevent such partitions. Other options
include allowing users to gossip with each other, or allowing users to contact
the Transparency Log over an anonymous channel.

Key Transparency provides users with a limited assurance that query responses
are authentic: a network attacker will not be able to forge false responses to
queries, but may provide responses which are up to `max_behind` milliseconds
stale. Key Transparency provides no privacy from network observers and does not
have the ability to authenticate specific users to the Transparency Log. To
mitigate these limitations, users SHOULD contact the Transparency Log over a
protocol that provides transport-layer encryption and an appropriate level of
authentication for both parties.

## Padding

As mentioned in {{Section 8.2 of ARCH}}, a Transparency Log may obscure the size
of its user base and the rate at which labels are updated by inserting random
leaves, referred to as padding, into the prefix tree. When using a cipher suite
from {{low-entropy-label}} or {{high-entropy-label}}, padding leaves added to a
Transparency Log's prefix tree are indistinguishable from leaves added in
response to "real" activity. However, these leaves may become distinguishable
when they are removed, if the Transparency Log removes padding leaves
differently than it removes real label-version pairs. For example, if padding
leaves are always removed after a fixed amount of time, then any leaf that is
removed before then or is not removed past that point is easily inferred to be
real.

This is most obviously a concern for Transparency Logs deployed with a
Third-Party Auditor. The `AuditorUpdate` structure provides the auditor with the
search key of every leaf that is added to or removed from the prefix tree in a
given log entry, which allows the auditor to link each removal to the log entry
where the removed leaf was added, and to see exactly which leaves are removed
together. However, users in every deployment mode are able to make similar
observations of the prefix tree: the shape of the proofs they receive reveals
the approximate number of leaves it contains, changes in the same search's
copath over time reveals the approximate number of changes that have occured,
and a `nonInclusionLeaf` result reveals an individual leaf that the user may
continue to observe over time. As a result, properly removing padding is
important regardless of deployment mode.

The recommended approach is for the Transparency Log to choose a series of ages
and, for each age, choose how many of the leaves added in a log entry will be
kept once that log entry reaches that age. For example, if every log entry adds
100 leaves to the prefix tree, the Transparency Log might keep 70 of them after
one week, 30 after one month, and 10 after one year. The first age needs to be
long enough that the log entry will have been included in a distinguished log
entry. Leaves are generally not removed at any other time unless removal is
deemed necessary for legal compliance or a similar external reason.

When a log entry reaches one of the chosen ages, the Transparency Log looks at
the leaves that were added in that log entry and are still in the prefix tree.
It keeps every real label-version pair that is still needed, such as those in
the search binary ladder for the label's greatest version, and removes every
real label-version pair that is no longer needed. It then randomly removes
padding leaves, stopping once the number of leaves originally added in the log
entry that are still in the prefix tree matches the number chosen for that age.
Real label-version pairs that are no longer needed are never kept in place of
padding: some observers, such as the label's owner, can recognize them, and
whether they were kept could reveal how much padding was added.

This pattern of deletions reveals nothing about real activity, since when leaves
are removed depends only on when they were added, and how many leaves remain is
decided in advance. This holds as long as the real label-version pairs that are
still needed never exceed the number chosen for that age, and there is always
enough padding left to make up the difference.


# IANA Considerations

This document requests the creation of the following new IANA registry:

* KT Cipher Suites ({{kt-cipher-suites}})

This registry should be under a heading of "Key Transparency",
and assignments are made via the Specification Required policy {{!RFC8126}}. See
{{de}} for additional information about the KT Designated Experts (DEs).

RFC EDITOR: Please replace XXXX throughout with the RFC number assigned to
this document.

## KT Cipher Suites

A cipher suite is a specific combination of cryptographic primitives and
parameters to be used in an instantiation of the protocol. Cipher suite names
follow the naming convention:

~~~ tls-presentation
uint16 CipherSuite;
CipherSuite KT_LVL_HASH_SIG_VRF = VALUE;
CipherSuite KT_LVL_HASH_SIG_HIGH_ENTROPY = VALUE;
CipherSuite KT_LVL_HASH_SIG_PUBLIC = VALUE;
~~~

The `_HIGH_ENTROPY` suffix is used for cipher suites that only provide privacy
for labels that are infeasible to guess. The `_PUBLIC` suffix is used for cipher
suites that provide no privacy for labels.

The columns in the registry are as follows:

- Value: The numeric value of the cipher suite.
- Name: The name of the cipher suite.
- Recommended: Whether support for this cipher suite is RECOMMENDED.
  Valid values are "Y", "N", and "D", as described below. The default value of
  the "Recommended" column is "N". Setting the Recommended item to "Y" or "D",
  or changing an item whose current value is "Y" or "D", requires Standards
  Action {{!RFC8126}}.
  - Y: Indicates that the item is RECOMMENDED. This only means that the
    associated mechanism is fit for the purpose for which it was defined.
    Careful reading of the documentation for the mechanism is necessary to
    understand the applicability of that mechanism. Mechanisms with limited
    applicability may be recommended, but in such cases applicability statements
    that describe any limitations of the mechanism or necessary constraints will
    be provided.
  - N: Indicates that the item's associated mechanism has not been evaluated and
    is not RECOMMENDED (as opposed to being NOT RECOMMENDED). This does not
    mean that the mechanism is flawed.
  - D: Indicates that the item is discouraged and SHOULD NOT be
    used. This marking could be used to identify mechanisms that might result in
    problems if they are used, such as a weak cryptographic algorithm or a
    mechanism that might cause interoperability problems in deployment.
- Reference: The document where this cipher suite is defined.

Initial contents:

| Value           | Name                               | R | Ref      |
|:----------------|:-----------------------------------|:--|:---------|
| 0x0000          | RESERVED                           | - | RFC XXXX |
| 0x0001          | KT_128_SHA256_MLDSA44_P256         | Y | RFC XXXX |
| 0x0002          | KT_128_SHA256_MLDSA44_Ed25519      | Y | RFC XXXX |
| 0x0003          | KT_128_SHA256_MLDSA44_HIGH_ENTROPY | Y | RFC XXXX |
| 0x0004          | KT_192_SHA384_MLDSA65_HIGH_ENTROPY | Y | RFC XXXX |
| 0x0005          | KT_256_SHA512_MLDSA87_HIGH_ENTROPY | Y | RFC XXXX |
| 0x0006          | KT_128_SHA256_MLDSA44_PUBLIC       | Y | RFC XXXX |
| 0x0007          | KT_192_SHA384_MLDSA65_PUBLIC       | Y | RFC XXXX |
| 0x0008          | KT_256_SHA512_MLDSA87_PUBLIC       | Y | RFC XXXX |
| 0xF000 - 0xFFFF | Reserved for Private Use           | - | RFC XXXX |

## KT Designated Expert Pool {#de}

Specification Required {{RFC8126}} registry requests are registered after a
three-week review period on the KT Designated Expert (DE) mailing list
<kt-reg-review@ietf.org> on the advice of one or more of the KT DEs. However, to
allow for the allocation of values prior to publication, the KT DEs may approve
registration once they are satisfied that such a specification will be
published.

Registration requests sent to the KT DEs' mailing list for review SHOULD use an
appropriate subject (e.g., "Request to register value in KT registry").

Within the review period, the KT DEs will either approve or deny the
registration request, communicating this decision to the KT DEs' mailing list
and IANA. Denials SHOULD include an explanation and, if applicable, suggestions
as to how to make the request successful. Registration requests that are
undetermined for a period longer than 21 days can be brought to the IESG's
attention for resolution using the <iesg@ietf.org> mailing list.

Criteria that SHOULD be applied by the KT DEs include determining whether the
proposed registration duplicates existing functionality, whether it is likely to
be of general applicability or useful only for a single application, and whether
the registration description is clear.

IANA MUST only accept registry updates from the KT DEs and SHOULD direct all
requests for registration to the KT DEs' mailing list.

It is suggested that multiple KT DEs who are able to represent the perspectives
of different applications using this specification be appointed, in order to
enable a broadly informed review of registration decisions. In cases where a
registration decision could be perceived as creating a conflict of interest for
a particular KT DE, that KT DE SHOULD defer to the judgment of the other KT DEs.


--- back

# Implicit Binary Search Tree {#appendix-implicit-search-tree}

The following Python code demonstrates efficient algorithms for navigating the
implicit binary search tree:

~~~ python
# The exponent of the largest power of 2 less than or equal to x. Equivalent to:
#   int(math.floor(math.log(x, 2)))
def log2(x):
    if x == 0:
        return 0
    k = 0
    while (x >> k) > 0:
        k += 1
    return k-1

# The level of a node in the tree. Leaves are level 0, their parents
# are level 1, etc. If a node's children are at different levels,
# then its level is the max level of its children plus one.
def level(x):
    if x & 0x01 == 0:
        return 0
    k = 0
    while ((x >> k) & 0x01) == 1:
        k += 1
    return k

# The root index of a search if the log has `n` entries.
def root(n):
    return (1 << log2(n)) - 1

# The left child of an intermediate node.
def left(x):
    k = level(x)
    if k == 0:
        raise Exception('node has no left child')
    return x ^ (0x01 << (k - 1))

# The right child of an intermediate node.
def right(x, n):
    k = level(x)
    if k == 0 or x == n-1:
        raise Exception('node has no right child')
    x = x ^ (0x03 << (k - 1))
    while x >= n:
        x = left(x)
    return x
~~~

# Binary Ladder {#appendix-binary-ladder}

The following Python code demonstrates efficient algorithms for computing the
versions of a label to include in a binary ladder:

~~~ python
# Returns the set of versions that would be looked up to establish that n was
# the greatest version of a label that existed.
def base_binary_ladder(n):
    out = []

    # Output powers of two minus one until reaching a value greater than n.
    while True:
        value = (1 << len(out)) - 1
        out.append(value)
        if value > n:
            break

    # Binary search between the established lower and upper bounds.
    lower_bound = out[-2]
    upper_bound = out[-1]

    while lower_bound+1 < upper_bound:
        value = (lower_bound + upper_bound) // 2
        out.append(value)
        if value <= n and value < (1 << 32):
            lower_bound = value
        else:
            upper_bound = value

    return [v for v in out if v < (1 << 32)]

# Returns the set of versions that would be looked up in a search binary ladder
# where the target version is t and the greatest version of the label that
# exists in a given version of the prefix tree is n.
def search_binary_ladder(
    t, n,
    left_inclusion = [], right_non_inclusion = []
):
    def would_end(v):
        # (Proof of inclusion for a version greater than t) OR
        # (Proof of non-inclusion for a version less than or equal to t)
        return (v <= n and v > t) or (v > n and v <= t)

    def would_be_duplicate(v):
        return (v in left_inclusion) or (v in right_non_inclusion)

    out = base_binary_ladder(n)
    end = next((i+1 for i,v in enumerate(out) if would_end(v)), len(out))
    filtered_out = [v for v in out[:end] if not would_be_duplicate(v)]

    return filtered_out

# Returns the set of versions that would be looked up in a monitoring binary
# ladder where the monitored version of the label is t.
def monitoring_binary_ladder(t):
    out = base_binary_ladder(t)
    filtered_out = [v for v in out if v <= t]

    return filtered_out
~~~


# CombinedTreeProof Implementation {#appendix-combined-tree}

The `CombinedTreeProof` structure is designed to provide all of the information
a user needs to evaluate the algorithms defined in this document with as little
overhead as possible. The main strategy used to reduce overhead is
deduplication, such that the same timestamp or prefix tree root value is never
provided twice. Another strategy used is providing data in the specific order
that it's required by the algorithm being executed, rather than explicitly
indicating which timestamp or proof belongs to which log entry.

As such, the generally simplest way to process a `CombinedTreeProof` is for an
implementation to execute the algorithms specified in this document, and have
the algorithm implementations call functions like `get_timestamp(x)` or
`get_search_ladder(x, target_ver)` where `x` is the log entry's position. These
functions can then pop the first timestamp or `PrefixProof` from the
corresponding field as a queue, and associate this value with the log entry `x`
for the purpose of deduplication and, eventually, evaluating the associated
inclusion proof. These functions can also evenly enforce the invariants that all
timestamps are monotonic, and that if there are multiple `PrefixProof`
structures from the same log entry, that they all compute the same prefix tree
root value.

A Transparency Log can construct a `CombinedTreeProof` with the same strategy
in reverse: it executes the same algorithms against its own data, and the first
time a timestamp or search proof would be requested for a log entry, it appends
the value to the corresponding field instead of popping it. Implementing the
prover and the verifier over a single shared implementation of the algorithms,
parameterized only by whether data is being recorded or consumed, guarantees
that both sides agree on the contents and order of every field.

## Worked Example

Consider a Transparency Log with 13 log entries, numbered 0 through 12, with
timestamps `T_0` through `T_12`. In the implicit binary search tree over these
entries, the root is entry 7, the right child of entry 7 is entry 11, and the
right child of entry 11 is entry 12, making entries 7, 11, and 12 the frontier.
Suppose that:

- A user previously observed the tree when it had 4 entries. From that time,
  the user retained the head value of the log tree's single full subtree (the
  balanced subtree with leaves 0 through 3) and the contents of log entry 3
  (the previous tree's only frontier entry): its timestamp `T_3` and its prefix
  tree root hash.
- The user now performs a greatest-version search for a label whose greatest
  version is 2. The versions looked up by a search binary ladder for target
  version 2 are, in order: 0, 1, 3, 2. Search key proofs for exactly these
  versions are provided in `SearchResponse.binary_ladder`.
- `T_12 - T_7` is greater than or equal to the Reasonable Monitoring Window
  while `T_12 - T_11` is less than it, so that entry 11 is the rightmost
  distinguished log entry. (Entry 7 is also distinguished: the bounding
  timestamps used to evaluate it are 0 and `T_12`.)

The user first updates their view of the tree, as described in
{{update-view-algorithm}}. The direct path of entry 3 in the new tree consists
only of entry 7, so the timestamps provided are that of entry 7, followed by
the timestamps of the remainder of the frontier:
`timestamps = [T_7, T_11, T_12]`.

The user then executes the greatest-version search described in
{{gv-algorithm}}. Identifying the rightmost distinguished log entry requires
the timestamps of entries 7, 11, and 12; all three are already associated, so
nothing further is provided in `timestamps`. The search then starts at entry
11:

- From entry 11, a search binary ladder for target version 2 performs the
  lookups 0, 1, 3, and 2. No lookup can be omitted, so the first `PrefixProof`
  contains four results, in lookup order: inclusion of version 0, inclusion of
  version 1, non-inclusion of version 3, and inclusion of version 2.
- From entry 12, the lookups for versions 0, 1, and 2 are omitted, as inclusion
  proofs for these versions were already provided for entry 11, which is to the
  left of entry 12. The lookup for version 3 is not omitted: a non-inclusion
  proof for version 3 was provided only for a log entry to the left, while
  omission would require one from a log entry to the right. The second
  `PrefixProof` therefore contains a single result: non-inclusion of version 3.

Both binary ladders terminate in a way that is consistent with version 2 being
the greatest that exists, and evaluating the two proofs produces candidate
prefix tree root hashes for entries 11 and 12.

At this point, entries 7, 11, and 12 have associated timestamps, but only
entries 11 and 12 have associated prefix tree root hashes. The `prefix_roots`
field therefore contains exactly one element: the prefix tree root hash of
entry 7. The user is now able to compute the leaf values of log entries 7, 11,
and 12.

Finally, the `inclusion` field allows the user to compute the root value of the
13-entry log tree from the three computed leaf values and the retained head of
the subtree with leaves 0 through 3. It contains, in left-to-right order: the
head value of the subtree with leaves 4 and 5, the value of leaf 6, the head
value of the subtree with leaves 8 and 9, and the value of leaf 10. In the
course of computing the root value, the user also computes the head values of
the full subtrees of the new tree (leaves 0 through 7, leaves 8 through 11, and
leaf 12), which it retains along with the log entries on the new frontier for
use in future queries.


# Log Entry Maximum Lifetime and the Reasonable Monitoring Window

The log entry maximum lifetime is an optional configuration parameter that a
Transparency Log can define to allow pruning. Transparency Logs are only
required to retain a logarithmic number of log entries that have passed their
maximum lifetime, and aren't required to retain any versions of the prefix tree
that have passed their maximum lifetime. This prevents the amount of storage
that the Transparency Log needs from growing infinitely over time, which
naturally allows the Transparency Log to remain operational much longer than it
otherwise would be able to.

The Reasonable Monitoring Window (RMW) is a similar but mandatory parameter
defined by the Transparency Log, and represents the general frequency with which
users are expected to monitor labels they own. The protocol creates roughly one
distinguished log entry per every interval of the RMW, and these distinguished
log entries act as common reference points for all users in their monitoring of
the Transparency Log.

Similar to how the log entry maximum lifetime bounds the amount of state that
the Transparency Log needs to maintain, the Reasonable Monitoring Window bounds
how long users need to retain certain monitoring-related state. Importantly, the
log entry maximum lifetime, if defined, will always be greater than the RMW.
This ensures that users are able to take advantage of the common reference
points provided by distinguished log entries prior to the Transparency Log
permanently deleting them.

The log entry maximum lifetime and the RMW can interact in somewhat subtle ways,
and this section hopes to clarify those interactions.

**The rightmost distinguished log entry is always on the frontier.** The
algorithm for computing distinguished log entries is structured such that if a
given log entry is distinguished, then its parent will always be distinguished
as well. Every log entry in the implicit binary search tree is either on the
frontier itself, or in the left subtree of a log entry that is on the frontier.
Given these two points, if a log entry is distinguished and not on the frontier,
then it has in its direct path a frontier log entry that is also distinguished
and to its right.

**The rightmost distinguished log entry is never expired.** This is obviously
true in the case where the rightmost distinguished log entry is the rightmost
log entry, since the rightmost log entry is never expired by definition.

If the rightmost distinguished log entry is not the rightmost log entry, then it
has a right child. Say that `T_i` is the timestamp of the rightmost
distinguished log entry and that `T_rightmost` is the timestamp of the rightmost
log entry. The right child of the rightmost distinguished log entry obviously
cannot itself be distinguished. Through the algorithm in
{{reasonable-monitoring-window}}, this corresponds to the statement that
`T_rightmost - T_i < RMW`. Since we know by definition that the RMW is less than
the log entry maximum lifetime, or that `RMW < ML`, this directly implies that
`T_rightmost - T_i < RMW < ML`, or that the rightmost distinguished log entry is
not expired.

This property is particularly important for the algorithms in KT since it means
that, once a distinguished log entry is created in a Transparency Log, there
will always be at least one unexpired distinguished log entry that users can
inspect and use as a common reference point for monitoring.

**The Contact Monitoring algorithm will always intersect the first distinguished
log entry established to its right.** The Contact Monitoring algorithm takes as
input a log entry that is, or was previously, to the right of the rightmost
distinguished log entry. It computes the direct path of this log entry and
checks that the (newly created) log entries on the right side of this path are
constructed correctly, stopping once it reaches the first distinguished log
entry. The claim here is that, assuming the monitored log entry doesn't itself
become distinguished, this algorithm always intersects the first distinguished
log entry established to the right of the monitored log entry. Equivalently, the
claim is that the algorithm terminates within a bounded amount of time, being
roughly the RMW.

Assume we know the position of the first distinguished log entry established to
the right of the monitored log entry. Then one of the following cases applies:

- **Case 1:** The monitored log entry is in the left subtree of the
  distinguished log entry. In this case, the claim of this section is
  true by definition.

- **Case 2:** The distinguished log entry is in the right subtree of the
  monitored log entry. Recalling that if a log entry is distinguished then its
  parent is also always distinguished, then in this case the monitored log entry
  is now itself distinguished. In this case, the Contact Monitoring algorithm
  removes the version of the label from monitoring without further inspection.

- **Case 3:** Neither of the above cases applies. In this case, there is a
  "middle" log entry where the monitored log entry is in its left subtree and
  the distinguished log entry is in its right subtree. Because the middle log
  entry is a parent of the distinguished log entry, it must be distinguished as
  well. This is a contradiction, since the distinguished log entry cannot be
  the "first" distinguished log entry if the middle log entry is distinguished
  and to its left.

**Assuming no clock skew and no Transparency Log outages, a user that performs
Contact Monitoring every interval of the RMW will never hit an expired log
entry.** Each Contact Monitoring request follows a path from a monitored log
entry to a frontier log entry. The frontier log entry, if it is not
distinguished, becomes the monitored log entry in the user's subsequent Contact
Monitoring request.

As a result of this structure, each Contact Monitoring request only inspects log
entries that were created since the prior Contact Monitoring request. If the
rightmost log entry's timestamp during the first request was `T_rightmost`, then
the rightmost log entry's timestamp during the subsequent request will be
approximately `T_rightmost + RMW`, and all inspected log entries will have a
timestamp in this range. Since the RMW is less than the log entry maximum
lifetime, no log entry in this range can be expired.

However, clock skew is permitted by the protocol, configurable by the
`max_ahead` and `max_behind` parameters, and some degree of service outages
is generally unavoidable. The maximum lifetime parameter needs to be set with
sufficient allowance for both of these eventualities.
