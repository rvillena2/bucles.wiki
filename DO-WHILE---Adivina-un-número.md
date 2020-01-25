```java
//El programa genera un número aleatorio y hay que adivinarlo
package bucles;
import java.util.*;


public class AdivinaNum {

	
	public static void main (String args[])
	{
		//Math.random devuelve un doble y queremos un int, hay que hacer un casting OJO parentesis
		int aleatorio = (int)(Math.random()*100);
		int numero=0;
		int intentos=0;
		Scanner teclado= new Scanner (System.in);
		//Do siempre se ejecuta, haz.... mientras....
		do {
			intentos++;
			System.out.println("Introduce un número");
			numero = teclado.nextInt();
			if(aleatorio<numero) 
				System.out.println("Más bajo");
			else if (aleatorio>numero) {
				System.out.println("Más alto");
			}
		}while (numero!=aleatorio);
	
		System.out.println("Es correcto. Conseguido en " +intentos +" intentos");
	}
	}



```