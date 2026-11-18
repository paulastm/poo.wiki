Time e Jogador para exemplificar o relacionamento de **Composição**.

**1. Classe Jogador**

```
public class Jogador {
    private String nome, posicao;

    public Jogador(String nome, String posicao) {
        this.nome=nome;
        this.posicao=posicao;
    }

    @Override
    public String toString() {
        return "Nome "+this.nome+" Posicao "+this.posicao;
    }
}
```

**2. Classe Time**
```
import java.util.*;//para List

public class Time {
    private String nomeTime;
    private List<Jogador> lista; //composicao

    public Time(String nome) {
        this.nomeTime = nome;
        //habilitando a lista, ainda sem jogadores
        lista = new ArrayList<>();

    }

    public void inserirJogador ( String nome, String posicao) {
        //a composicao de fato
        Jogador jogador = new Jogador(nome, posicao);
        lista.add(jogador); 
    }

    public void imprimeTime () {
        System.out.println("Nome do time: "+this.nomeTime);
        for (Jogador j: lista){
            System.out.println(j); //chama toString do Jogador
        }
    }
}
```

**3. Principal**
```
public class Principal {
    public static void main(String[] args) {
        Time meuTime = new Time("Grêmio");
        meuTime.inserirJogador("Joao", "Atacante");
        meuTime.inserirJogador("Leonan", "Goleiro");
        meuTime.inserirJogador("Luis", "Lateral esquerda");

        meuTime.imprimeTime();

    }
}
```

Tarefa: incluir as seguintes funcionalidades
* Construir um menu com o projeto de jogadores
* Cadastro
* Remover
* Imprimir Lista
* Pesquisador jogador
* Sair


Questão 2: AlunoRegular, ALunoBolsista e Turma.