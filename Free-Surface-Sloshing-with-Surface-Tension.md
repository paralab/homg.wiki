# Free Surface Sloshing with Surface Tension
* [Parameters](#parameters)
  * [Bond Number](#bond-number)
  * [Mesh Subdivisions and FEM Order](#mesh-subdivisions-and-fem-order)
  * [Container Type](#container-type)
  * [Desired Number of Eigenvalues and Shift Parameter](#desired-number-of-eigenvalues-and-shift-parameter)
* [Containers](#containers)
  * [Box](#box)
  * [Cylinder](#cylinder)
  * [Bowl](#bowl)
  * [Parametric Cylinder](#parametric-cylinder)
* [Usage](#usage)
  * [Initialize Problem](#initialize-problem)
  * [Solve](#solve)
## Parameters
### Bond Number
The parameter that characterizes the balance of gravitational forces and surface tension forces on the surface of the fluid is known as the bond number. This value is a dimensionless number that relates the difference of pressure on the surface, the length scale of the opening of the container, acceleration due to gravity, and surface tension. Since the important feature of this study is understanding the shape of free surfaces with respect to container shape an surface tension, it is necessary to discuss how the bond number and surface tension relate. Since surface tension appears in the denominator of the ratio, as the bond number increases, the surface tension actually decreases. This means that in order to reproduce the non-surface tension results, a sufficiently large value for 'Bo' must be supplied. Then similarly, setting 'Bo' to a very small number close to zero corresponds to a very large amount of surface tension.
### Mesh Subdivisions and FEM Order
In order to discretize the domains corresponding to each container shape, it is necessary to transform a simple 3D cube grid into the desired container shape. The total size of the problem and the resulting accuracy can then be set by deciding how many times the original cube grid is subdivided along each dimension. The current iteration of this code simplifies this by taking only a single parameter 'd' which is the number of subdivisions along each dimension.
In addition to the mesh subdivisions, there is also an input parameter 'k' which controls the order of the FEM basis functions. Increasing the order of the basis elements can increase accuracy but also increases the problem size dramatically. Increasing the value of 'k' increases the number of points in the mesh for each element. This value should be set to 1 unless there is a specific need for higher order basis functions.
### Desired Number of Eigenvalues and Shift Parameter
Since calculating the complete set of eigenpairs for this system is computationally expensive and beyond the scope of the project, a method that calculates only a certain number of eigenpairs is employed. This parameter 'n_evals' then corresponds to the number of eigenpairs for which to be solved. It is important to note that for this specific problem, the actual number of eigenpairs that will be returned is less than the value assigned to 'n_evals'. The reason for this is that there are complex and negative eigenvalues that are not relevant to the study and are removed from the final output.
In addition to 'n_evals', a target parameter 'sigma' must be supplied. This targets a specific value during the eigensolve and the 'n_evals' eigenpairs will be close to the targeted eigenvalue 'sigma'.
### Container Type
The main goal of this method is to study the fundamental sloshing modes for a variety of container shapes. In order to achieve this, a few simple, pre-built containers have been included with this code. The specific details of each of these containers and how they can be used can be found in the following section.
## Containers
### Box
The simplest container provided is the box container. This corresponds to not transforming the original 3D cube grid and is essentially the default container. To use this container, set the container_type to the string 'box'.
### Cylinder
The cylinder container is an important domain to study since it is one for which an exact solution is known. While this container is a bit more complicated than the box container, it is mathematically the simplest case. In order to use this container, set the container_type to the string 'cylinder'.
### Bowl

The bowl is a container that is shaped like a half-sphere of radius 1. This container could have a parameter introduced in future versions to cut a sphere at different heights. To use this container, set container_type to 'bowl'.

### Parametric Cylinder

One of the important goals of the free surface sloshing study is to understand how container shapes affect the shape of the free surface. Toward this goal, I have included a cylinder container shape that involves a parameter. This parameter controls the radius of the base of the cylinder with respect to the top. Two parametric cylinders have been included, 'pcylhalf' which has the base of the cylinder half the radius of the top, and 'pcyldouble' which has the base twice the radius of the top.

## Usage
### Initialize Problem
The first step in solving this problem using the provided code is to call initialize_problem from the freesurface class. This function takes the mesh subdivisions 'd', the FEM order 'k', and the container type and returns a set of matrices S, SF, MF, and Mm. These matrices form the final coupled system of equations and do not change unless the problem size or container type changes.

`[S, SF, MF, Mm] = freesurface.initialize_problem(d, k, container_type);`

### Solve
Once the problem has been initialized and the matrices necessary have been constructed, they can be passed to the 'solve' function in the freesurface class along with the bond number and solver-specific parameters 'sigma' and 'n_evals'. Since the underlying matrices S, SF, MF, Mm don't change with different bond numbers, the problem can be solved for a range of bond numbers without initializing the problem each time.

`[evals, evecs] = freesurface.solve(Bo, sigma, n_evals, S, SF, MF, Mm);`

The output of this function is then a list of eigenvalues 'evals' and then a list of the corresponding eigenvectors 'evecs'. Each individual eigenvector is then broken down into two parts. The first (1+kd)^3 elements correspond to the velocity potential throught the entire container and then the final (1+kd)^2 elements correspond to the surface displacement.