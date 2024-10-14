# Compile and Debug with ```Visual Studio Code```

```cmd
tsc.exe --di --opt_level=0 --emit=exe example.ts
```

file: launch.json
```JSON
{
	"name": "(Windows) tsc.exe - EXE",
	"type": "cppvsdbg",
	"request": "launch",
	"program": "${workspaceFolder}/../../__build/tsc/windows-msbuild-debug/bin/tsc.exe",
	"args": [
		"-emit=exe",
		"--di",
		"-mtriple=x86_64-pc-windows-msvc",
		"--no-default-lib",
		"C:/example.ts",
	],
	"stopAtEntry": false,
	"cwd": "${workspaceFolder}",
	"environment": [
		{ "name": "GC_LIB_PATH", "value": "${workspaceFolder}/../../__build/gc/msbuild/x64/debug/Debug" },
		{ "name": "LLVM_LIB_PATH", "value": "${workspaceFolder}/../../__build/llvm/msbuild/x64/debug/Debug/lib" },
		{ "name": "TSC_LIB_PATH", "value": "${workspaceFolder}/../../__build/tsc/windows-msbuild-debug/lib" },
	]
}
```