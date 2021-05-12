Pasos a seguir con una instalación limpia de ubuntu 20.04 mínima.

 - Se requiere interfaz gráfica, se usa la interfaz por defecto, gnome.
 - Instalar todas las actualizaciones.
 - En una terminal.

   - Ir al directorio home del usuario: 
     ```
     cd ~
     ```
   - Descargar CGAL 5.2.1:
     ```
     wget https://github.com/CGAL/cgal/releases/download/v5.2.1/CGAL-5.2.1.zip
     ```
   - Descomprimir CGAL: 
     ```
     unzip CGAL-5.2.1.zip
     ```
   - Instalar build-essential, make y cmake:
     ```
     sudo apt install -y build-esential make cmake
     ```
   - Instalar libgmp-dev, libmpfr-dev, libboost-dev, libcgal-qt5-dev:
     ```
     sudo apt install -y libgmp-dev libmpfr-dev libboost-dev libcgal-qt5-dev
     ```
   - Compilar e instalar CGAL 5.2.1:
     ```
     mkdir -p ~/CGAL-5.2.1/build
     cd ~/CGAL-5.2.1/build
     cmake -DCGAL_HEADER_ONLY=OFF -DCMAKE_BUILD_TYPE=Release ..
     make
     sudo make install
     ```
   - Descargar el proyecto:
     ```
     cd ~
     sudo apt install -y git ; instalar git
     git clone https://github.com/robz25/Proyecto1_IE0724.git
     ```
   - Compilar el proyecto:
     ```
     cd ~/Proyecto1_IE0724
     cmake -B build -DCMAKE_BUILD_TYPE=Release
     make
     ```
   - Ejecutar el Proyecto:
     ```
     cd ~/Proyecto1_IE0724/build
     ./Proyecto ../puntos.txt
     ```