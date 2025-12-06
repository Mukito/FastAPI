# INICIO

### Type hints (anotações de tipo) 
 * São uma forma de indicar, dentro do código, quais os tipos de dados uma variável, parâmetro ou retorno de função.

Eles **não mudam** o comportamento do python em tempo de execução, porque Python continua sendo uma linguagem dinamicamente tipada.
Porém, eles ajudam muito na organização e leitura do código, além de permitir que ferramentas externas façam análise estática, como:

 * *mypy*
 * *pyright*
 * o próprio VSCode (Pylance)

-------------------------------------------

## 👉 Por que usar type hints?

Eles trazem vários benefícios práticos:

### ✔ Código mais claro

Mesmo meses depois, você olha para a função e entende imediatamente o que ela espera receber e retornar.

### ✔ Menos bugs

Ferramentas de análise conseguem avisar quando você passa um tipo errado para uma função.

### ✔ Melhor autocomplete

As IDEs ficam “mais inteligentes” ao sugerir métodos e atributos.

### ✔ Facilita trabalhar em equipes

Outros desenvolvedores entendem mais rápido a intenção do código.

------------------------------------------

## 👉 Um exemplo simples

Sem type hints:
```python
def somar(a, b):
    return a + b
```

Com type hints:
```python
def somar(a: int, b: int) -> int:
    return a + b

```

Aqui indica-se que:
 * `a` deve ser um inteiro
 * `b` deve ser um inteiro
 * a função retorna um inteiro

-------------------------------------------

## 👉 Type hints com variáveis
```python
idade: int = 30
nome: str = "Fabiano"
ativo: bool = True
```

------------------------------------------
## 👉 Type hints mais avançados

Listas, dicionários, tuplas etc.
```python
from typing import List, Dict, Tuple

valores: List[int] = [1, 2, 3]
config: Dict[str, str] = {"tema": "dark", "versao": "1.0"}
coord: Tuple[float, float] = (34.5, 18.2)
```

Opcional (pode ser um tipo ou None)
```python
from typing import Optional

def buscar(id: int) -> Optional[str]:
    return None
```

Union (aceita mais de um tipo)
```python
from typing import Union

def formatar(x: Union[int, float]) -> str:
    return str(x)
```

Classes personalizadas
```python
class Usuario:
    def __init__(self, nome: str):
        self.nome = nome

def processar(usuario: Usuario) -> None:
    print(usuario.nome)
```

-----------------------------------------------------

## 👉 Em resumo

Type hints são **anotações que descrevem os tipos esperados**, tornando o código:

 🔹 mais legível <br>
 🔹 mais seguro <br>
 🔹 mais fácil de manter <br>
 🔹 mais profissional <br>



