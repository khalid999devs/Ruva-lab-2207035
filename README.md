# Ruva-lab-2207035

Ruva is a small programming language made with Flex and Bison for the compiler design lab.

## Build

```
make
```

## Run

Write the program in input.txt and run

```
./ruva
```

The output is shown on screen and also saved in output.txt. If a module.txt file is present it is read first, so its constants can be used in input.txt.

## Examples

Each folder inside examples has its own input.txt. To run one

```
cd examples/5-loops
../../ruva
```

## Clean

```
make clean
```
