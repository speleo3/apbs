.. _mgprol:

mgprol
======

Select the prolongation (coarse-to-fine interpolation) operator used by the multigrid solver in :ref:`mgauto`, :ref:`mgmanual`, and :ref:`mgpara` calculations.
This keyword is optional.
The syntax is:

.. code-block:: bash

   mgprol { type }

where ``type`` is one of:

``operator``
  Operator-based prolongation (default).
  The interpolation weights are derived from the discretized operator, so coarse-grid corrections respect the jump in dielectric coefficient at the molecular surface.
  This typically reduces the number of multigrid iterations by a factor of two or more on large grids.

``trilinear``
  Trilinear interpolation with fixed geometric weights.
  This was the only working option in earlier APBS versions; use it to reproduce older results exactly.

Both settings converge to the same solution within the solver tolerance (see :ref:`etol`).
The selected operator is reported as ``Multigrid prolongation`` in the calculation summary.
