Exemplo: formas de pagamento; polimorfismo; interface.
O código a seguir é somente uma ideia inicial.

### 1. Interface Pagamento
```
public interface Pagamento {
    void processarPagamento();
}
```

### 2. classe Pix
```
public class Pix implements Pagamento {
    private String chavePix;
    private double valorCompra;

    public Pix(String chave, double compra) {
        this.chavePix = chave;
        this.valorCompra=compra;
    }

    @Override
    public void processarPagamento() {
        System.out.println("\n=== PAGAMENTO VIA PIX ===");
        System.out.println("Chave PIX: " + chavePix);
        System.out.println("Valor da Compra: R$ " + String.format("%.2f", valorCompra));
        System.out.println("Pagamento realizado com sucesso!");
        
    }
}
```
### 3. classe CartaoCredito
```
public class CartaoCredito implements Pagamento {
    private String nomeTitular, nroCartao;
    private double valorCompra;

    public CartaoCredito(String nome,String nCartao, double compra) {
        this.nomeTitular=nome;
        this.nroCartao=nCartao;
        this.valorCompra=compra;
    }

    @Override
    public void processarPagamento() {
        System.out.println("\n=== PAGAMENTO POR CARTÃO DE CRÉDITO ===");
        System.out.println("Titular: " + nomeTitular);
        System.out.println("Número do Cartão: " + nroCartao);
        System.out.println("Valor da Compra: R$ " + String.format("%.2f", valorCompra));
        System.out.println("Pagamento realizado com sucesso!");
    }
    
}
```
### 4. Classe BoletoBancario
```
public class BoletoBancario implements Pagamento {
    private String codigoBoleto;
    private double valorCompra;

    public BoletoBancario(String codigoBoleto, double valorCompra) {
        this.codigoBoleto = codigoBoleto;
        this.valorCompra = valorCompra;
    }

    @Override
    public void processarPagamento() {
        System.out.println("\n=== PAGAMENTO POR BOLETO BANCÁRIO ===");
        System.out.println("Código do Boleto: " + codigoBoleto);
        System.out.println("Valor da Compra: R$ " + String.format("%.2f", valorCompra));
        System.out.println("Pagamento realizado com sucesso!");
    }

}
```
### 5. Classe MainPagamento
```
import java.util.Scanner;

public class MainPagamento {
    public static void menu () {
        System.out.println("=== SISTEMA DE PAGAMENTO ===");
        System.out.println("1 - Cartão de Crédito");
        System.out.println("2 - PIX");
        System.out.println("3 - Boleto Bancário");
        System.out.print("Escolha uma opção: ");
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Pagamento pagamento = null;

        menu();
        int opcao = sc.nextInt();
        sc.nextLine();

        switch (opcao) {

            case 1: //CartaCredito
                System.out.print("Nome do Titular: ");
                String nome = sc.next();

                System.out.print("Número do Cartão: ");
                String numeroCartao = sc.nextLine();
               
                System.out.print("Valor da Compra: ");
                double valorCartao = sc.nextDouble();

                pagamento = new CartaoCredito(nome, numeroCartao, valorCartao);
                break;

            case 2: //Pix
                System.out.print("Chave PIX: ");
                String chavePix = sc.next();

                System.out.print("Valor da Compra: ");
                double valorPix = sc.nextDouble();

                if (valorPix <= 0) {
                    System.out.println("Erro: o valor da compra deve ser maior que zero.");
                }

               pagamento = new Pix(chavePix, valorPix);
               break;

            case 3: //Boleto
                System.out.print("Código do Boleto: ");
                String codigoBoleto = sc.next();

                System.out.print("Valor da Compra: ");
                double valorBoleto = sc.nextDouble();
                
                pagamento = new BoletoBancario(codigoBoleto, valorBoleto);
                break;

            default:
                System.out.println("Erro: opção inválida. Escolha 1, 2 ou 3.");
                return;
        }

        pagamento.processarPagamento();
        sc.close();
    }
    
}
```