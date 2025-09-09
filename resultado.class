package fag;

import java.util.Scanner;

public class resultado {

    public static void main(String[] args) {
        Scanner ver = new Scanner(System.in); 
        
        System.out.println("Qual é o seu nome?");
        String nome = ver.nextLine();

        int soma = 0; 
        int nota;

        // laço para ler 3 notas
        for (int i = 1; i <= 3; i++) {  
            System.out.println("Digite a " + i + "ª nota:");
            nota = ver.nextInt(); 
            soma += nota;  
        }

        // calcula a média
        int media = soma / 3;

        // define o status
        String status;
        if (media >= 7) {  
            status = "Aprovado";
        } else {
            status = "Reprovado";
        }

        // chama o método para exibir resultado formatado
        exibirResultado(nome, media, status);

        
    }

    // Método para exibir o resultado formatado
    public static void exibirResultado(String nome, int media, String status) {
        System.out.println("                          ");
        System.out.println("Aluno: " + nome);
        System.out.println("Média: " + media);
        System.out.println("Status: " + status);
     
    }
}
