
# 🛡️ Jogo de Heróis - Classe e Objetos em JavaScript

## 📌 Descrição
Este projeto implementa uma classe genérica para representar um **herói de aventura** em JavaScript.  
O herói possui **nome**, **idade**, **tipo** e um método **atacar**, que exibe uma mensagem personalizada conforme seu tipo.

Projeto ideal para praticar:
- Variáveis
- Operadores
- Laços de repetição
- Estruturas de decisão
- Funções
- Classes e Objetos

---

## 🚀 Funcionalidades
- Criar heróis de diferentes tipos.
- Cada tipo de herói possui um **ataque único**:
  - 🧙‍♂️ **Mago** → magia  
  - ⚔️ **Guerreiro** → espada  
  - 🥋 **Monge** → artes marciais  
  - 🥷 **Ninja** → shuriken  

---

## 📂 Estrutura do Código

```javascript
class Heroi {
  constructor(nome, idade, tipo) {
    this.nome = nome;
    this.idade = idade;
    this.tipo = tipo;
  }

  atacar() {
    let ataque;

    if (this.tipo === "mago") {
      ataque = "magia";
    } else if (this.tipo === "guerreiro") {
      ataque = "espada";
    } else if (this.tipo === "monge") {
      ataque = "artes marciais";
    } else if (this.tipo === "ninja") {
      ataque = "shuriken";
    } else {
      ataque = "ataque desconhecido";
    }

    console.log(`O ${this.tipo} atacou usando ${ataque}`);
  }
}
```

---

## 📌 Exemplo de Uso
```javascript
const heroi1 = new Heroi("Artemis", 25, "mago");
const heroi2 = new Heroi("Thor", 30, "guerreiro");

heroi1.atacar(); // O mago atacou usando magia
heroi2.atacar(); // O guerreiro atacou usando espada
```

---

## 📜 Saída Esperada
```
O mago atacou usando magia
O guerreiro atacou usando espada
O monge atacou usando artes marciais
O ninja atacou usando shuriken
```

---

## 🖥️ Como Executar
1. Tenha o **Node.js** instalado.
2. Salve o código em um arquivo `.js`.
3. No terminal, execute:
   ```bash
   node nome-do-arquivo.js
   ```

---

## 📄 Licença
Este projeto é de uso livre para fins educacionais.
