```java
package bucles;
import java.util.*;
//Pedir 5 números y escribir la suma total.
public class sumatotal {
public static void main (String args[]) {
Scanner teclado= new Scanner(System.in);
int sumatotal = 0;	

	for(int i=0; i<5; i++) {
		System.out.println("Introduce un número");
		int num= teclado.nextInt();
		sumatotal=sumatotal+num;
		
		}
	
	
	System.out.println(sumatotal);
	
}



}



```