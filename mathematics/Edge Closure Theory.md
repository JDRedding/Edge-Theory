# Edge Closure Theory
*ABBA, BCCB, and CAAC*

## Abstract

This note formalizes the edge-closure patterns

```text
ABBA
BCCB
CAAC
```

using elementary set theory and relational mappings.

The central observation is that closure need not require inspection of an unknown domain. Closure may occur entirely through boundary relations. A sealed region can participate in a closed relational structure through its edge alone.

This motivates the interpretation of the Relational Dynamic Geometry (RDG) Q□ box as a boundary object rather than a characterized interior. Q□ functions as an admitted but undefined region that participates in relational closure through its edge relations without requiring inspection of its internal structure. Readers seeking a  broader formulation, axiomatic development, and associated constructions should consult the Relational Dynamic Geometry repository, as those topics are beyond the scope of the present exposition.

---

# Horizon Principle

Edge Theory is not concerned with the characterization of regions, objects, interiors, or contents.

Its subject is the edge.

Let:

```text
Edge(X,Y)
```

denote an admissible distinction between any two relationally separable domains X and Y.

The horizon is not what lies beyond the edge.

The horizon is the edge itself.

Formally:

```text
Horizon(X,Y) = Edge(X,Y)
```

The endpoints are not primary.

The edge is primary.

Thus:

```text
Characterization(X)
    is optional

Characterization(Y)
    is optional

Existence(Edge(X,Y))
    is sufficient
```

The horizon therefore requires no commitment regarding the internal structure of either side of the distinction.

Closure operates on the horizon relation itself.

Consequently:

```text
Closure
    depends on Edge(X,Y)

Closure
    does not depend on
    Characterization(X)

Closure
    does not depend on
    Characterization(Y)
```

The theory therefore refuses premature characterization of either side of a distinction.

The edge alone is sufficient.

The horizon is the edge.

# Definitions

Let:

```text
U = total territory

A = admissible characterized region

C = sealed unknown region (Q□)

B = boundary relation between A and C
```

Assume:

```text
A ⊂ U

C ⊂ U

A ∩ C = ∅
```

and define

```text
B = ∂(A,C)
```

as the relational edge separating the admissible region from the sealed region.

No assumptions are made about the internal structure of C.

---

# Principle of Boundary-Admissibility

The interior of C is never required.

Only the existence of the boundary is required.

Thus:

```text
Known(A)
```

does not imply

```text
Known(C)
```

but may still imply

```text
Known(B)
```

and therefore permit closure.

---

# Pattern ABBA

## Form

```text
A → B → B → A
```

or

```text
A ↔ B
```

with explicit return symmetry.

## Interpretation

The admissible region reaches the boundary and returns.

No traversal of the interior occurs.

Symbolically:

```text
A
 ↓
B
 ↑
A
```

This is the minimal edge-closure.

---

# Pattern BCCB

## Form

```text
B → C → C → B
```

## Interpretation

The boundary acknowledges the existence of the sealed region without opening it.

The structure closes around the box.

```text
Boundary
    →
Sealed Region
    →
Boundary
```

No characterization of the interior is required.

Only admission of the sealed region as a formal object.

---

# Pattern CAAC

## Form

```text
C → A → A → C
```

## Interpretation

The unknown anchors admissible structure without becoming admissible itself.

The map begins and ends against the horizon.

```text
Unknown
    →
Admissible Structure
    →
Unknown
```

The interior remains sealed throughout.

---

# Composite Closure

Combining the three patterns yields:

```text
ABBA
BCCB
CAAC
```

or graphically

```text
A ↔ B
B ↔ C
C ↔ A
```

which forms a closed relational triad.

```text
      B
     / \
    /   \
   A-----C
```

where:

```text
A = characterized structure

B = boundary relation

C = sealed unknown
```

Closure is achieved without inspecting C.

---

# Edge Closure Theorem

Let:

```text
C
```

be an uncharacterized region.

If a boundary relation

```text
B = ∂(A,C)
```

is admissible, then relational closure may be established over

```text
{A,B,C}
```

without characterization of the interior of C.

Proof sketch:

1. Closure relations operate on adjacency.
2. Adjacency requires boundary distinction.
3. Boundary distinction does not require interior inspection.
4. Therefore closure may occur through edge relations alone.

QED.

---

# Relation to Q□

Q□ is not a hidden object.

Q□ is a sealed participation condition.

Formally:

```text
Q□ ≠ characterization(C)
```

Instead:

```text
Q□ = admission(C)
```

subject to

```text
Interior(C)
    remains undefined.
```

The box participates in closure through its edge.

---

# Horizon Principle

The horizon is not what lies beyond the boundary.

The horizon is the boundary itself.

Thus:

```text
Existence(Horizon)
    is describable

Contents(Beyond Horizon)
    are not required
```

The theory therefore refuses premature characterization of the unknown.

---

# Diagonal Remainder Principle

Every claim of completed closure generates a residual horizon.

Let:

```text
M = map
```

Then:

```text
Diagonal(M)
```

denotes the residue not exhausted by M.

The horizon is therefore:

```text
H(M) = Diagonal(M)
```

and Q□ serves as the formal admission of this diagonal remainder.

---

# Conclusion

ABBA, BCCB, and CAAC define a boundary-based closure system.

The closure does not require characterization of the unknown.

It requires only:

```text
A  = admissible structure

B  = boundary distinction

C  = admitted but undefined region
```

The edge is sufficient.

The interior remains sealed.

Q□ formalizes this principle by admitting participation without granting characterization.

The horizon is preserved as the diagonal remainder of every attempted closure.
