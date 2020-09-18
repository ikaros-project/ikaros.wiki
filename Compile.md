## Compile and run Ikaros
1. Change directory into ikaros/Build

```
cd ikaros/Build
```

2. Run cmake

```
cmake ..
```

3. Run make

```
make
```

### Tips

1. To prepare compilation for debug vs release mode use 
```
cmake -DCMAKE_BUILD_TYPE=Debug ..
```
```
cmake -DCMAKE_BUILD_TYPE=Release ..
```

2. To compile in parallel use the j flag with the number of parallel processes.
```
make -j8 
```