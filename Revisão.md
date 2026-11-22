### Exemplo para interface.
Completar a questão 1.
``` java
public interface Loja {
    double DESCONTO_PADRAO = 0.1;
    //equivale public static final double DESCONTO_PADRAO = 0.1;
    //em uma interface os atributos são sempre constantes.
    
}
```

```java
class Produto implements Loja {
    private String nome;
    private double preco;


    public double calcularPrecoFinal(float valorInicial){
        return valorInicial * DESCONTO_PADRAO;
    }
}
//precisa concluir a atividade
```
