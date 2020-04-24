Please ensure all software requirements that are mentioned on the [Quick Start](https://github.com/amansahil/Group_24_SDI_SOFT20091/wiki/Code-Contribution-and-Maintenance-Guide#quick-start) section of the [Contribution Guide](https://github.com/amansahil/Group_24_SDI_SOFT20091/wiki/Code-Contribution-and-Maintenance-Guide) are met.

## Running the code using the terminal
### Building binaries
If you don't have a `BUILD` folder in the root directory run the following command.

```shell
mkdir BUILD
```
To build the binaries run the following command for `Linux`. If you are compiling for another OS please change the `spec` argument (As you can see below, this is for `linux-g++`).

```shell
cd BUILD
qmake -o Makefile ../SRC/SRC.pro -spec linux-g++ CONFIG+=qtquickcompiler
```

### Compiling Binaries

To compile the binaries run the following command in the `BUILD` folder.

```shell
make
```

### Running the app 

To run the app run the following command in the `BUILD` folder.

```shell
./SRC
```

## Running the code using QT creator
![Open](https://user-images.githubusercontent.com/33552991/77384686-ec3d4780-6d7d-11ea-9ffe-15f998bad97f.png)

If you have Qt creator installed simply open the `SRC.pro` the folder in the `SRC` directory with the QT creator GUI.