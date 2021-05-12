Pasos a seguir con una instalación limpia de ubuntu 20.04 mínima.

 - Se requiere interfaz gráfica, se usa la interfaz por defecto, gnome.
 - Instalar todas las actualizaciones.
 - En una terminal.
   - Instalar programas y librerías requeridas:
     ```
     sudo apt install -y build-essential make cmake git
     sudo apt install -y libgmp-dev libmpfr-dev libboost-dev libcgal-qt5-dev
     ```
   - Descargar y descomprimir CGAL 5.2.1:
     ```
     cd ~
     wget https://github.com/CGAL/cgal/releases/download/v5.2.1/CGAL-5.2.1.zip
     unzip CGAL-5.2.1.zip
     ```
   - Compilar e instalar CGAL 5.2.1:
     ```
     cd ~/CGAL-5.2.1
     cmake -B build -DCGAL_HEADER_ONLY=OFF -DCMAKE_BUILD_TYPE=Release
     cmake --build build --config Release
     cd build
     sudo make install
     ```
   - Descargar el proyecto:
     ```
     cd ~
     git clone https://github.com/robz25/Proyecto1_IE0724.git
     ```
   - Compilar el proyecto:
     ```
     cd ~/Proyecto1_IE0724
     cmake -B build -DCMAKE_BUILD_TYPE=Release
     cmake --build build --config Release
     ```
   - Ejecutar el proyecto:
     ```
     cd ~/Proyecto1_IE0724/build
     ./Proyecto1 ../puntos.txt
     ```