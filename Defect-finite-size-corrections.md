# Under construction
<a href="https://github.com/pylada/pylada-defects">pylada framework</a> + FHI-aims manual, S4.12: Formation energies of charged defects

Theory for finite size corrections is outlined <a href="http://iopscience.iop.org/article/10.1088/0965-0393/17/8/084002/meta">here</a>.

Methodology of the pylada framework is outlined <a href="https://arxiv.org/abs/1611.00825">here</a>.

* Potential alignment: shift of core states from pDOS plot?
* Image-charge correction: control.in key word `charge` for ionized defects, key word `DFPT dielectric` + pylada Ewald solver
* Band-filling correction for shallow defects: from calculated band structure?

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful:<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>