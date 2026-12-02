.. _OKRs 2027:

================
sysctl OKRs 2027
================

.. note::
   This is a draft!!!!

Objective 1 ⏳: Provide contextual info on series and the subsystem in general
==============================================================================
Motivation is to increase awareness on what is needed in the subsystem, avoid
misunderstandings and have a way to point to the docs.

**Key Result 1.1 ⏳:**
----------------------
Upstream relevant features and fixes in sysctl core.

**Key Result 1.2 ⏳:**
----------------------
Evaluate Track all sysctl patch sets through `sysctl patchwork`_

.. note::
   Give this one year more. It has not really been used.

**Key Result 1.3 ⏳:**
----------------------
At least once a linux kernel release, update the notes about current development
in `sysctl ReadTheDocs web site`_

.. _sysctl patchwork: https://patchwork.kernel.org/project/sysctl/list/
.. _sysctl ReadTheDocs web site: https://sysctl-rtd.readthedocs.io/en/latest

Objective 2 ⏳: Const qualify the net directory ctl_tables
==========================================================
The motivation is to const qualifying ctl_table structs prevents unintended
modification of proc_handler function pointers by placing them in the .rodata
section.

**Key Result 2.1 ⏳:**
----------------------
  1. Const qualify the net directory

**Key Result 2.2 ⏳:**
----------------------
  1. Const qualify the ctl_tables that depend on net directory
    - iwcm_ctl_table (depend on net)
    - ucma_ctl_table (depend on net)

Objective 3 ⏳: change enxter{1,2} type from void* to ulong
===========================================================
This depends on O4. Here I'm guessing that we would still have to handle
outliers (like net), but they would be much less.

**Key Result 3.1 ⏳:**
----------------------
Implement an alternative to the places where exter{1,2} are not used as min/max


**Key Result 3.2 ⏳:**
----------------------
Change the type of extern{1,2} to ulong

