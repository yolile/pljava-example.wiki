## How to install pljava in Ubuntu

**1. Instalar java (java 8 en este caso)**

sudo add-apt-repository ppa:webupd8team/java

sudo apt-get update

sudo apt-get install oracle-java8-installer

**1.1 Configurar variables de entorno java**

sudo apt-get install oracle-java8-set-default

**2. Instalar postgres y dependencias de plugin maven nar**

sudo apt-get install postgresql postgresql-contrib

sudo apt-get install postgresql-server-dev-9.3

sudo apt-get install libkrb5-dev

sudo apt-get install libecpg-dev

**2.1 Configurar entorno de postgres a jvm**

sudo gedit /etc/postgresql/9.3/main/environment 

agregar: JAVA_HOME='/usr/lib/java'

**3. Instalar maven y verificar que se tenga g++**

sudo apt-get install maven

sudo apt-get install g++

**4. Instalar git**

sudo apt-get install git

**5. Clonar pljava de su repo y compilar:**

git clone https://github.com/tada/pljava.git

cd pljva

mvn clean package

**6. El clean package genera una carpeta importante: pljava-packaging/target que tiene el archivo pljava.tar.gz, descomprimirlo**

cd pljava-packaging/target

tar zxfv pljava.tar.gz

**7. Dentro de la carpeta descomprimida se generan 3 archivos importantes: pljava.jar, pljava.so e install.sql, hay que copiar los archivos pljava.jar y pljava.so dentro de las librerias de postgres**

sudo cp pljava.jar pljava.so /usr/lib/postgresql/9.3/lib/**

**8. Y el archivo install.sql e unistall.sql dentro de una carpeta cualquiera, en este caso, para ser ordenados:**

sudo cp install.sql uninstall.sql /usr/share/postgresql-9.3-pljava/

**9. Luego hay que modificar el archivo postgresql.conf, para incluir el pljava**

sudo gedit /etc/postgresql/9.3/main/postgresql.conf

dynamic_library_path = '$libdir:/usr/lib/postgresql/9.3/lib/'

pljava.classpath = '/usr/lib/postgresql/9.3/lib/pljava.jar'

pljava.libjvm_location = '/usr/lib/jvm/java-8-oracle/jre/lib/amd64/server/libjvm.so'

**10. Agregar al archivo /etc/ld.so.conf lo siguiente**

/usr/lib/jvm/java-8-oracle/jre/lib/amd64

/usr/lib/jvm/java-8-oracle/jre/lib/amd64/server

**11. Reiniciar**

sudo ldconfig

sudo service postgres restart

**12. Crear enlace simbolico para libjvm.so**

sudo ln -s /usr/lib/jvm/java-8-oracle/jre/lib/amd64/server/libjvm.so /usr/lib libjvm.so

**13. Instalar la bd**

sudo -u postgres psql < /usr/share/postgresql-9.3-pljava install.sql