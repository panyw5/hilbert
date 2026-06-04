# Data Representations

This file documents how definitions are realized in code.


# Guidlines (MANDATORY)

## Naming
Variable naming should be self-explanatory, and reflect the nature of the represented concept. Abreviations could be used if they are widely used, or eaisly understood in the context of the project.

Variable naming should closely follow the mathematical or physical notation that are documented in the [definitions](../definitions/index.md). Follow standard and widely used conventions if not documented.

Name of variables representing complicated concepts or same concept from different origin/perspective should reflect these details:
- what it is
- where/how it is from/constructed
- in what format


### Examples

- A Lie algebra class could be named `LieAlgebra`. A Lie algebra instance could be named `g`, or `algebra`. An affine Lie algebra class could be named `AffineLieAlgebra`, and an instance could be named `affine_g` or `affine_algebra`, or `algebra`, `alg` if the context is clear.
- A same Weyl group element may be constructed from different packages or methods. Use `weyl_element_from_sage` to emphasize the element is constructed from Sage. `weyl_element_from_simple_reflections` to emphasize the element is constructed from simple reflections. `affine_weyl_element_from_semidirect_product` to emphasize the element is constructed from the semidirect product of a finite Weyl group and a translation group.
- The same object may be represented in different ways. Use `to_XXX` to perform conversion. For example, `.to_fundamental_weight_basis()` to convert a weight to fundamental_weight_basis.

## Object structure

If an object or a quantity is derived from another object or quantity, the code implimentation should reflect this relationship: use **methods** and **properties**, or **class inheritance**.

