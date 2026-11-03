Exemplos para aula de classe abstrata.\
**1. Classe Animal**
```
public abstract class Animal {
    protected String nome;
    public Animal(String  nome) {
        this.nome=nome;

    }

    public abstract void emitirSom() ;
    
}
```

**2. Classe Cachorro**
```
public class Cachorro extends Animal{
    public Cachorro(String nome){
        super(nome);
    }

    @Override
    public void emitirSom() {
       System.out.println("Au au!");
        
    }
    
}
```
**3. Classe de Teste**
```
public class MainAbs {
    public static void main(String[] args) {
        Cachorro cc = new Cachorro("Rex");
        cc.emitirSom();

        //Gato gg = new Gato("Mingau");
        //gg.emitirSom();

    }
}
```