```java
//Calcular factorial de un número

package bucles;
import java.util.*;
public class calculofact {

	public static void main(String[] args) {
		Scanner teclado = new Scanner(System.in);
		//factorial n =n * (n - 1)...1, inicializamos a 1 porque multiplicará 
		double factorial=1;
		
		System.out.println("Este programa calcula el factorial de un número. Introduce un número");
		int num = teclado.nextInt();
		
		for(int i=num; i>0; i--)
		{
			factorial *= i;
		}
		System.out.println(factorial);
		teclado.close();
	}

}

```