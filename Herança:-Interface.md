### Exemplo para aula de herança múltipla.
**Herança múltipla**: É a capacidade de uma classe herdar características (atributos e comportamentos) de mais de uma classe pai ao mesmo tempo.\
**Interface**: recurso da linguagem java para implementar herança múltipla.
### 1. Classe Veículo
```
public class Veiculo {
    protected String modelo;

    public Veiculo(String modelo) {
        this.modelo = modelo;
    }

    public void exibirModelo() {
        System.out.println("Modelo: " + modelo);
    }
}
```
###  2. Interface Voador
```
public interface Voador {

    void voar();
}
```
### 3. Interface Dirigivel
```
public interface Dirigivel {
    void dirigir();
}

```
### 4. Classe CarroVoador **(classe filha**)
```
//classe filha herda de Veiculo e implementa 2 interfaces
public class CarroVoador extends Veiculo implements Dirigivel, Voador {
    public CarroVoador(String modelo){
        super(modelo);

    }
    @Override
    public void dirigir() {
        System.out.println(modelo + "está dirigindo na estrada.");
        
    }

    @Override
    public void voar() {
        System.out.println(modelo+"está voando.");
        
    }
    
}

```
### 5. Main
```
public class Main {
    public static void main(String[] args) {
        CarroVoador objCarroVoador = new CarroVoador("SkyCar X");
        objCarroVoador.exibirModelo();
        objCarroVoador.dirigir();;
        objCarroVoador.voar();
    }
}
```
