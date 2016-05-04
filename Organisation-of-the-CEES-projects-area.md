Organization of CEES projects
CEES projects are organised as follows: /projects/cees is the main area. Access is for those in the seq454 unix user group (the name is a relict from when we first started using this area). Please check that files and folders you create have the right permissions:

chgrp -R seq454 yourfolder

chmod -R 770 yourfolder

chmod -R g+s yourfolder

The last command ensures that the chosen permissions are given to new files and folders as well.

It is possible to restrict access to a subgroup of those that are inn the seq454 group, please ask Lex Nederbragt.



[CEES projects](https://cdn.rawgit.com/uio-cees/hpc/master/images/CEES_projects.svg)

<a href="https://cdn.rawgit.com/uio-cees/hpc/master/images/CEES_projects.svg">
  <img src="https://cdn.rawgit.com/uio-cees/hpc/master/images/CEES_projects.svg" width="100%" height="500
  ">
</a>
