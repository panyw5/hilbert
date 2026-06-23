# Data Representations

This file documents how math definitions are realized in code.


# Guidlines (MANDATORY)

## Preparation
Before implementing any code, **FOLLOW THESE STEPS**:
- Determine/list the math or physics objects/quantities to be represented in code.
- Determine the conceptual/mathematical/physical relations between these objects/quantities.
- Produce a dependency graph/diagram, ask user for approval and feedback, and update until the graph is finalized.
- Design the variable naming, code structure and api to reflect the dependency graph, and ask user for approval and feedback until the design is finalized.
- Start implimenting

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

## Object relational structure

If an object or a quantity is derived from another object or quantity, the code implimentation should reflect this relationship: use **methods** and **properties**, or **class inheritance**. Avoid global api functions to derive one object from another unless necessary.

If an object is derived from another object, the initialization of the derived object should ONLY take that object as input, and **nothing more**.

### Examples

- DO: `lie_algebra.hcheck`
- DONT: `hcheck(lie_algebra)`
- DO: `lie_algebra.weyl_group().simple_reflection(i)`
- DONT: `simple_reflection(lie_algebra, i)`
- DO: `weyl_group = WeylGroup(lie_algebra)`
- DONT: `weyl_group = WeylGroup(lie_algebra, cartan_matrix)`
