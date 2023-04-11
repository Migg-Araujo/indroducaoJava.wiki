Abaixo deixarei o código dos exercícios para correção.

### EXERCÍCIO 1

import java.util.Scanner;

public class EX1 {

    public static void main(String[] args){

        double a;
        double b;
        double c;
        double d;

        Scanner ET=new Scanner(System.in);

        System.out.print("\nDigite a primeira nota: ");
        a=ET.nextDouble();
        System.out.print("\nDigite a segunda nota: ");
        b=ET.nextDouble();
        System.out.print("\nDigite a terceira nota: ");
        c=ET.nextDouble();
        System.out.print("\nDigite a quarta nota: ");
        d=ET.nextDouble();

        a=(a+b+c+d)/4;

        if(a>=8.5){
            System.out.print("\nVocê foi Aprovado.");
        }else if(a<=6){
            System.out.print("\nVocê foi Retido.");
        }else{
            System.out.print("\nVocê esta no Exame.");
        }
    }
}


***

### EXERCÍCIO 2

import java.util.Scanner;

public class EX2 {

    public static void main(String[] args){

        double a;
        double b;
        double c;

        Scanner ET=new Scanner(System.in);

        System.out.print("\nDigite o primeiro valor: ");
        a=ET.nextDouble();
        System.out.print("\nDigite o segundo valor: ");
        b=ET.nextDouble();
        System.out.print("\nDigite o terceiro valor: ");
        c=ET.nextDouble();

        if(a<b && a<c){
            System.out.print("\n"+a);
            if(b<c){
                System.out.print("\n"+b);
                System.out.print("\n"+c);
            }else{
                System.out.print("\n"+c);
                System.out.print("\n"+b);
            }
        }else if(b<c){
            System.out.print("\n"+b);
            if(a<c){
                System.out.print("\n"+a);
                System.out.print("\n"+c);
            }else{
                System.out.print("\n"+c);
                System.out.print("\n"+a);
            }
        }else{
            System.out.print("\n"+c);
            if(a<b){
                System.out.print("\n"+a);
                System.out.print("\n"+b);
            }else{
                System.out.print("\n"+b);
                System.out.print("\n"+a);
            }
        }
    }
}


***

### EXERCÍCIO 3

import java.util.Scanner;
import java.lang.Math;

public class EX3 {

	public static void main(String[] args) {
		
		double a;
		double b;
		double c;
		double Delta;
		double x1;
		double x2;
		
	Scanner ET = new Scanner(System.in);
		
		System.out.print("\nApresente o primeiro Valor: \n");
		a = ET.nextDouble();
		System.out.print("\nApresente o segundo Valor: \n");
		b = ET.nextDouble();
		System.out.print("\nApresente o terceiro Valor: \n");
		c = ET.nextDouble();

		Delta= (b*b) -(4*a*c);
		if(Delta>0) {
			x1= (-(b)+(Math.sqrt(Delta)))/(2*a);
			System.out.print(x1+"\n");
			x2= (-(b)-(Math.sqrt(Delta)))/(2*a);
			System.out.print(x2+"\n");
		}else if(Delta==0) {
			x1= -(b)/2*a;
			System.out.print(x1+"\n");
		}else {
			System.out.print("\nDelta Menor que zero!!!\n");
		}
		

	}

}