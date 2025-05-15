Welcome to the programa1 wiki!
# Pasos para programar desde la terminal

1-Crear una carpeta en la cual vamos a ingresar nuestro archivo, para esto usaremos el comando "mkdir"

2-situarnos en la carpeta, para desplazarnos en esta deberemos hacer uso del comando "cd" con la direccion o "cd .." en caso de querer salir.

3-dentro de nuestra carpeta usaremos el comando "vim" y con este crearemos el archivo agregando la terminacion .java ejemplo:" vim Holamundo.java"

4-en el archivo agregaremos las siguientes lineas de codigo (todo lo que esta dentro del main es lo que se ejecuta): 
public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("Hola Mundo");
    }
}

5-para salir usaremos la tecla esc y teclearemos wq

6-para compilar usaremos el comando "javac" junto con el nombre de nuestro archivo ejemplo: "javac Holamundo.java"

7-seguido a esto se ejecutara y debido a que el mensaje unicamente imprime un hola mundo lo veras en la terminal.

