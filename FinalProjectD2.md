docs/docstrings.md
New petsc4py Docstrings — 2D Heat Equation (DMDA TS version)
MA402 Final Project, NC State University, Spring 2026

Three petsc4py methods used in the final Heat2D implementation are documented below. Each was selected due to sparse or indirect documentation in petsc4py, and traced through Cython → PETSc C sources.

1. DMDA.createGlobalVec (used for self.u)
C Source Mapping
Layer	Location
Python method	petsc4py/PETSc/DMDA.pyx → createGlobalVec
Cython call	DMCreateGlobalVector(dm, &vec)
C header	include/petscdm.h
C implementation	src/dm/impls/da/dageti.c

Cython:

def createGlobalVec(self):
    cdef Vec v
    CHKERR(DMCreateGlobalVector(self.dm, &v))
    return Vec(v)

The underlying PETSc function allocates a parallel global vector consistent with the DMDA layout, including ghost regions depending on configuration.

NumPy-Style Docstring
def createGlobalVec(self):
    """
    Create a global vector compatible with the DMDA grid.

    Wraps `DMCreateGlobalVector`. The resulting Vec has a layout
    consistent with the structured grid defined by the DMDA object,
    including degrees of freedom per node and parallel decomposition.

    This vector is used as the *primary state variable* in PDE solvers.

    Returns
    -------
    Vec
        PETSc vector sized according to the DMDA global grid.

    Notes
    -----
    - This vector is distributed across MPI ranks.
    - Ghost values are managed automatically when used with
      `DM.getVecArray`.
    - Must be used instead of manually allocating Vecs for DMDA-based PDEs.

    See Also
    --------
    DM.createLocalVec : local (ghosted) version of the vector.
    DM.getVecArray    : NumPy-style access to DMDA data.

    C source: `src/dm/impls/da/dageti.c`
    """
2. DMDA.getVecArray (core array access in initialize + ifunction)
C Source Mapping
Layer	Location
Python method	petsc4py/PETSc/DMDA.pyx → getVecArray
Cython call	DMDAVecGetArray(dm, vec, &array)
C header	include/petscdmda.h
C implementation	src/dm/impls/da/dageti.c

Cython:

def getVecArray(self, Vec v):
    cdef void *array
    CHKERR(DMDAVecGetArray(self.dm, v.vec, &array))
    return array

This provides a NumPy-like structured view of distributed PETSc vectors.

NumPy-Style Docstring
def getVecArray(self, vec):
    """
    Access DMDA vector data as a structured NumPy-like array.

    Wraps `DMDAVecGetArray`. Returns a 2D (or 3D) array view of the
    distributed PETSc Vec consistent with the DMDA grid layout.

    Parameters
    ----------
    vec : PETSc.Vec
        Global or local vector associated with this DMDA.

    Returns
    -------
    array-like
        Writable array view of the Vec data.

    Notes
    -----
    - This is a *view*, not a copy.
    - Must be used in conjunction with PETSc array lifecycle rules.
    - Changes are automatically reflected in the underlying Vec.
    - Requires proper ghost updates (`VecGhostUpdateBegin/End`)
      for correctness in stencil operations.

    Critical Behavior
    -----------------
    - Accessing neighbors (i±1, j±1) requires ghost points.
    - Failure to update ghosts leads to undefined PDE residuals.

    C source: `src/dm/impls/da/dageti.c`
    """
3. TS.solve (time integration driver)
C Source Mapping
Layer	Location
Python method	petsc4py/PETSc/TS.pyx → solve
Cython call	TSSolve(ts, u)
C header	include/petscts.h
C implementation	src/ts/interface/ts.c

Cython:

def solve(self, Vec u):
    CHKERR(TSSolve(self.ts, u.vec))

This is the main time-stepping driver controlling implicit/explicit PDE evolution.

NumPy-Style Docstring
def solve(self, u):
    """
    Advance the solution vector in time using the configured TS.

    Wraps `TSSolve`. This function performs the full time integration
    loop from the current time `t0` to `t_end`, using the solver
    configuration (method type, timestep, nonlinear solver, etc.).

    Parameters
    ----------
    u : PETSc.Vec
        Initial condition vector. On output, contains the solution
        at final time.

    Returns
    -------
    Vec
        The same vector object, updated in-place.

    Notes
    -----
    - Calls the full PETSc time-stepping loop internally:
        TS -> SNES (if implicit) -> linear solver -> residual eval
    - Requires:
        - TS.setIFunction
        - TS.setTimeStep
        - TS.setMaxTime
    - Uses ghosted DMDA arrays during residual evaluation.

    Common Failure Modes
    --------------------
    - “Vec locked for read-only access” → array not restored properly
    - incorrect ghost updates → stencil corruption
    - missing TS.setUp() → incomplete solver initialization

    C source: `src/ts/interface/ts.c`
    """
Call Path Trace (Python → C)
1. DMDA.getVecArray(u)
Heat2D.initialize()
    → self.dm.getVecArray(u)
        → petsc4py/DMDA.pyx
            → DMDAVecGetArray()
                → src/dm/impls/da/dageti.c
                
2. TS.solve(u)
Heat2D.solve()
    → ts.solve(u)
        → petsc4py/TS.pyx
            → TSSolve()
                → src/ts/interface/ts.c
                    → TSExecuteStep()
                        → SNES (implicit theta method)
                        
3. DMDA.createGlobalVec()
Heat2D.__init__()
    → dm.createGlobalVec()
        → petsc4py/DMDA.pyx
            → DMCreateGlobalVector()
                → src/dm/impls/da/dageti.c