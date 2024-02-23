Welcome to the calixto-rz-uboot wiki!

>Here are the steps for creating u-boot.

## Host system requirements

### Prepare the compiler toolchain

>Go to this [link](https://bitbucket.org/calixtolinuxplatform/calixto-rzg2-toolchain/wiki/Home) to setup the compiler

>Clone the U-boot repository 

```shell
git clone https://github.com/eaglelinuxplatform/calixto-rz-uboot.git
```

### Building the U-boot.
>Enter into the calixto-rz-uboot directory

```shell
cd calixto-rz-uboot/
```
> Now checkout the current branch
```shell
git checkout v2021.10
```
>Create default configuration
```shell
make {CHIP}_calixto_{SOM}_{DDR}_defconfig O=.out 
```
>[!Note]
> * DDR values are 1GB,2GB  
> * SOM values are optima,versa
> * CHIP values are rzg2l,rzv2l

>finally this will create u-boot.bin in .out folder
```shell
make -j$(nproc) O=.out
```

