1- A)

public static void retangulo(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            System.out.print("* ");
        }
        System.out.println();
    }
}

B)

public static void diagSupEsq(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n - i; j++) {
            System.out.print("* ");
        }
        System.out.println();
    }
}

C)

public static void diagSupDir(int n) {
    for (int i = 0; i < n; i++) {

        for (int j = 0; j < i; j++) {
            System.out.print("  ");
        }

        for (int j = 0; j < n - i; j++) {
            System.out.print("* ");
        }

        System.out.println();
    }
}

D)

public static void diagInfEsq(int n) {
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            System.out.print("* ");
        }
        System.out.println();
    }
}

E)

public static void diagInfDir(int n) {
    for (int i = 1; i <= n; i++) {

        for (int j = 0; j < n - i; j++) {
            System.out.print("  ");
        }

        for (int j = 0; j < i; j++) {
            System.out.print("* ");
        }

        System.out.println();
    }
}

F)

import java.util.Scanner;

public class SimuladorMetas {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Valor atual: ");
        double saldo = sc.nextDouble();

        System.out.print("Depósito mensal: ");
        double deposito = sc.nextDouble();

        System.out.print("Meta final: ");
        double meta = sc.nextDouble();

        int meses = 0;

        while (saldo < meta) {
            saldo += deposito;
            meses++;
        }

        System.out.println("Meses necessários: " + meses);
        System.out.println("Saldo final: " + saldo);

        sc.close();
    }
}

G)

import java.util.Scanner;

public class AuditoriaSensores {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int totalLeituras = 0;
        double soma = 0;
        double maior = Double.MIN_VALUE;

        while (true) {
            System.out.print("Digite o valor (0 para encerrar): ");
            double valor = sc.nextDouble();

            if (valor == 0) {
                break;
            }

            totalLeituras++;
            soma += valor;

            if (valor > maior) {
                maior = valor;
            }
        }

        if (totalLeituras > 0) {
            double media = soma / totalLeituras;

            System.out.println("Total de leituras: " + totalLeituras);
            System.out.println("Maior valor: " + maior);
            System.out.println("Média: " + media);
        } else {
            System.out.println("Nenhuma leitura válida.");
        }

        sc.close();
    }
}
