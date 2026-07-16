# Compile, Run, and Debug with ```Visual Studio Code```, ```CMake```, ```cmd```

### Jit
```cmd
tslang.exe example.ts
```

### Command line to compile
```cmd
tslang.exe --di --opt_level=0 --emit=exe example.ts
```

### Compile in Visual Studio Code 
```cmd
tslang.exe --new Test1
cd Test1
code
```

### Compile with CMake
```cmd
tslang.exe --cmake Test1
cd Test1
cmake --preset default && cmake --build --preset default
```