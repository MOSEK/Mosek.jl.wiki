appendcone
----------

::

  function appendcone
  ( task_:: MSKtask,
    conetype_:: Int32,
    conepar_:: Float64,
    submem_:: Array{Int})

* ``task::     MSKtask`` An optimization task.
* ``conetype:: Int32`` Specifies the type of the cone.
* ``conepar::  Float64`` This argument is currently not used. Can be set to 0.0.
* ``submem::   Array{Int}`` Variable subscripts of the members in the cone.


Appends a new conic constraint to the problem. Hence, add a constraint

..math::

    \hat{x} \in \mathcal{C}

to the problem where :math:`\mathcalC` is a convex cone. :math:`\hatx` is a subset of the variables
which will be specified by the argument ``submem`` .

Depending on the value of ``conetype`` this function appends a normal
( ``conetype.quad`` ) or rotated quadratic cone ( ``conetype.rquad`` ).
Define

..math::

    \hat{x} =  x_{\mathtt{submem}[0]},\ldots,x_{\mathtt{submem}[\mathtt{nummem}-1]}

. Depending on the value of ``conetype`` this function appends one of the constraints:

* Quadratic cone ( ``conetype.quad`` ) :

  ..math::

      \hat{x}_0 \geq \sqrt{\sum_{i=1}^{i<\mathtt{nummem}} \hat{x}_i^2}
  
* Rotated quadratic cone ( ``conetype.rquad`` ) :
  ..math::

      2 \hat{x}_0 \hat{x}_1 \geq \sum_{i=2}^{i<\mathtt{nummem}} \hat{x}^2_i, \quad \hat{x}_{0}, \hat{x}_1 \geq 0
  


Please note that the sets of variables appearing in different conic
constraints must be disjoint.

