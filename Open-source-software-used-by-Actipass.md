# Actipass is made possible by following open source software

1. Open Movement project

   a) CWA file import (Dan Jackson, 2019-2020):

     <https://github.com/digitalinteraction/openmovement/blob/master/Software/Analysis/Matlab/CWA_readFile.m>

   b) [estimateCalibration.m](https://github.com/digitalinteraction/openmovement/blob/master/Software/Analysis/Matlab/estimateCalibration.m) (Nils Hammerla, 2014) which is based on [GGIR Autocalibration function](https://cran.r-project.org/web/packages/GGIR/vignettes/GGIR.html)  by Vincent T van Hees, Zhou Fang and Jing Hua Zhao

      <https://github.com/digitalinteraction/openmovement/blob/master/Software/Analysis/Matlab/estimateCalibration.m>
2. ActivPAL Micro 3 file import: activpal-utils-matlab:

   <https://github.com/R-Broadley/activpal_utils-matlab>

3. ActiGraph .gt3x file import (from version 2026.11.5): the C++ parser of the R package read.gt3x (Tuomo Nieminen, John Muschelli and contributors), ported to the MATLAB MEX function readGT3xMex. read.gt3x and readGT3xMex are licensed under the [European Union Public Licence (EUPL) v1.2](https://github.com/Ergo-Tools/ActiPASS/blob/main/LICENSES/EUPL-1.2.txt); the licence, a notice and the source readGT3xMex.cpp are installed with Actipass.

   <https://github.com/THLfi/read.gt3x>

   Source of readGT3xMex: <https://github.com/Ergo-Tools/ActiPASS/tree/main/utils/ActiGraph>

   From version 2026.11.6, readGT3xMex reads the .gt3x (zip) file in memory with miniz 3.0.2 (Rich Geldreich, RAD Game Tools and Valve Software), licensed under the MIT licence. The miniz licence text is in NOTICE-readGT3xMex.txt, installed with Actipass.

   <https://github.com/richgel999/miniz>

4. Colour maps for figures: brewermap (Stephen Cobeldick, 2014-2022), with the ColorBrewer colour schemes (Cynthia Brewer, Mark Harrower and The Pennsylvania State University), licensed under the Apache License 2.0.

   <https://github.com/DrosteEffect/BrewerMap>

5. Colour names for figures: rgb.m (Kristján Jónasson, University of Iceland, 2009), public domain.

   <https://mathworks.com/matlabcentral/fileexchange/24497-rgb-triple-of-color-name-version-2>

6. Run-length encoding: rle.m, a modified version of the run-length encoding function by Stefan Eireiner (2004), based on code by Peter J. Acklam.

7. Actipass desktop app: built with Tauri (MIT or Apache License 2.0) and Svelte (MIT licence), and their open-source dependencies.

   <https://tauri.app> and <https://svelte.dev>

8. Experimental "Motus" cadence algorithm (from version 2026.12.1): findCadenceMotus.m is a MATLAB port of the step-rate estimator (cadence.py) of ActiMotus (Copyright (c) 2025, Motus), licensed under the BSD 3-Clause licence.

   <https://github.com/actimotus/actimotus>

9. Inspiration from following Java encryption examples

   a) <https://gist.github.com/mikofski/7028865>

   b) <http://javadigest.wordpress.com/2012/08/26/rsa-encryption-example/>

   c) <http://stackoverflow.com/a/19435226/1020470>
