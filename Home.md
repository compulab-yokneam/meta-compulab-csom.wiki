# Welcome to the meta-compulab-csom wiki!

## `Branch ~ Machine` compatibility matrix
|BRN:v~MCH:>|`cl-som-imx6ul`|`cl-som-imx6`|`cm-fx6-evk`|`cl-som-imx7`|
|-|-|-|-|-|
|`Kroghot`||x|x||
|`Morty`|x|x|x|x|

## Branch
|Branch|Command|
|-|-|
|`Kroghot`|`export IMX_BRANCH=imx-4.1-krogoth`|
|`Morty`|`export IMX_BRANCH='imx-morty -m imx-4.1.33-7ulp_beta.xml'`|

## Machine
|Machine|Command|
|-|-|
|`cm-fx6-evk`|`export MACHINE=cm-fx6-evk`|
|`cl-som-imx6ul`|`export MACHINE=cl-som-imx6ul`|
|`cl-som-imx6l`|`export MACHINE=cl-som-imx6`|
|`cl-som-imx7`|`export MACHINE=cl-som-imx7`|

## Distro
|Distro|Command|
|-|-|
|`fsl-imx-fb`|`export DISTRO=fsl-imx-fb`|
|`fsl-imx-x11`|`export DISTRO=fsl-imx-x11`|
|`fsl-imx-xwayland`|`export DISTRO=fsl-imx-xwayland`|
|`fsl-imx-wayland`|`export DISTRO=fsl-imx-wayland`|

## Image
|Image|Command|
|-|-|
|`fsl-image-gui`|`export IMAGE=fsl-image-gui`|
|`fsl-image-qt5`|`export IMAGE=fsl-image-qt5`|
|`compulab-eval-image-xfce`|`export IMAGE=compulab-eval-image-xfce`|

## Image~DISTRO dependency

|Image:v~BACKEND(distro):>|`fb`|`x11`|`wayland`|`xwayland`|
|-|-|-|-|-|
|`fsl-image-gui`|x|x|x|x|
|`fsl-image-qt5`|x|x|x|x|
|`compulab-eval-image-xfce`||x|||