# Ejecutando Ejemplo de Voronoi de CGAL

## Descargar Release y Descomprimirlo

```
wget https://github.com/CGAL/cgal/releases/download/v5.2.1/CGAL-5.2.1.zip
unzip CGAL-5.2.1.zip
```

## Compilar CGAL e Instalar
```
cd CGAL-5.2.1
mkdir build && cd build
cmake -DCGAL_HEADER_ONLY=OFF -DCMAKE_BUILD_TYPE=Release ..
make
sudo make install
```

## Correr Ejemplos
```
cd examples/Voronoi_Diagram_2
cmake -DCGAL_DIR=$CMAKE_INSTALLED_PREFIX/lib/CGAL -DCMAKE_BUILD_TYPE=Release .
make
```