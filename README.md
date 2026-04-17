# 📌 Lista Linear - Inserção Ordenada Decrescente

## 📖 Descrição
Este projeto implementa, em Java, um algoritmo para inserção de elementos em um vetor mantendo a ordenação **decrescente**.

O método percorre o array, encontra a posição correta e realiza o deslocamento dos elementos para inserir o novo valor.

---

## 🚀 Funcionalidades
- Inserção de elementos em ordem decrescente
- Deslocamento automático dos valores no array
- Implementação simples e didática

---

## 🛠️ Tecnologias utilizadas
- Java

---


## 💻 Exemplo de uso

```java
int[] lista = {100, 80, 60, 40, 0};

Main obj = new Main();
lista = obj.inserirOrdenadoDecrescente(lista, 70);

for (int num : lista) {
    System.out.print(num + " ");
}
````

### ✅ Saída esperada:

```
100 80 70 60 40
```

---

## ⚠️ Observações

* O array deve possuir **espaço livre** para inserção (ex: último valor vazio como `0`)
* Caso o array esteja cheio, o último elemento será sobrescrito

---

## 🚀 Melhorias futuras

* Criar versão com redimensionamento automático
* Utilizar `ArrayList` para maior flexibilidade
* Validar entradas e evitar erros de índice

---

# 📌 Linear List - Descending Ordered Insertion

## 📖 Description

This project implements, in Java, an algorithm to insert elements into an array while maintaining **descending order**.

The method scans the array, finds the correct position, and shifts elements to insert the new value.

---

## 🚀 Features

* Insert elements in descending order
* Automatic element shifting
* Simple and educational implementation

---

## 🛠️ Technologies

* Java

---
## 💻 Usage Example

```java
int[] lista = {100, 80, 60, 40, 0};

Main obj = new Main();
lista = obj.inserirOrdenadoDecrescente(lista, 70);

for (int num : lista) {
    System.out.print(num + " ");
}
```

### ✅ Expected Output:

```
100 80 70 60 40
```

---

## ⚠️ Notes

* The array must have **empty space** for insertion
* If the array is full, the last element will be overwritten

---

## 🚀 Future Improvements

* Implement dynamic resizing
* Use `ArrayList` for flexibility
* Add input validation

```
