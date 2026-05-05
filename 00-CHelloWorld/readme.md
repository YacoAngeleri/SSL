# Hello, World!

## Compilador

- **Compilador:** GCC (w64devkit)
- **Versión del compilador:** 13.2.0
- **Versión de C:** C23 (C2x)

## Compilación

Con GCC directamente:
```bash
gcc -std=c2x -o hello hello.c
```

Con Make:
```bash
make hello
```

## Ejecución

Con GCC directamente:
```bash
./hello
```

Redirigiendo la salida a `output.txt`:
```bash
./hello > output.txt
```

Con Make (compila y redirige a `output.txt` automáticamente):
```bash
make run
```