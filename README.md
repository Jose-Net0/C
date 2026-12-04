# Algoritmos e Estruturas de Dados em C / C++

Repositório contendo implementações clássicas de **Estruturas de Dados** (**Pilha** e **Fila** implementadas manualmente com `struct` e vetores estáticos) e exercícios de lógica de programação desenvolvidos durante a graduação em **Licenciatura em Computação (IFTM)**.

> **Perfil de Programação Competitiva (Beecrowd):** [judge.beecrowd.com/pt/profile/968928](https://judge.beecrowd.com/pt/profile/968928)

---

## Implementações no Repositório

| Arquivo | Estrutura de Dados | Descrição do Algoritmo |
| :--- | :---: | :--- |
| [`01_inversao_string_pilha.cpp`](01_inversao_string_pilha.cpp) | **Pilha (`LIFO`)** | Empilha os caracteres de uma palavra e desempilha para exibi-la na ordem inversa |
| [`02_criptografia_vogais_pilha.cpp`](02_criptografia_vogais_pilha.cpp) | **Pilha (`LIFO`)** | Mantém as consoantes na ordem original e utiliza uma pilha para inverter e reposicionar as vogais ao final |
| [`03_palindromo_pilha.cpp`](03_palindromo_pilha.cpp) | **Pilha (`LIFO`)** | Verifica se uma string lida é um palíndromo comparando a sequência original com o desempilhamento |
| [`04_fila_vogais_consoantes.cpp`](04_fila_vogais_consoantes.cpp) | **Fila (`FIFO`)** | Lê uma sequência de caracteres até `.` e separa dinamicamente em duas filas distintas (vogais e consoantes) |

---

## Como Compilar e Executar

Utilizando o compilador **GCC / G++** no terminal:

```bash
g++ 03_palindromo_pilha.cpp -o palindromo
./palindromo
```

No Windows (PowerShell / CMD com MinGW):

```powershell
g++ 03_palindromo_pilha.cpp -o palindromo.exe
.\palindromo.exe
```
