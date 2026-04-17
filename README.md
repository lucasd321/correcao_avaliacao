📌 Lista Linear - Inserção Ordenada Decrescente
🇧🇷 Descrição

Este projeto contém uma implementação simples em Java para manipulação de listas (arrays), com foco na inserção de elementos mantendo a ordenação decrescente.

O método inserirOrdenadoDecrescente realiza o deslocamento dos elementos dentro do vetor para abrir espaço em uma posição específica (indice).

⚙️ Funcionamento
Recebe:
Um vetor de inteiros (int[] lista)
Um novo valor a ser inserido (novoValor)
O índice onde o valor deve ser inserido (indice)
Move todos os elementos à direita do índice uma posição para frente
Retorna o vetor atualizado

⚠️ Observação:
O método atual não insere diretamente o valor (novoValor), apenas faz o deslocamento dos elementos.

💻 Exemplo de uso
int[] lista = {100, 80, 60, 40, 20};

Lista obj = new Lista();
lista = obj.inserirOrdenadoDecrescente(lista, 50, 2);
🚀 Melhorias possíveis
Inserir automaticamente o valor na posição correta
Validar limites do índice
Redimensionar o array caso esteja cheio
📌 Linear List - Descending Ordered Insertion
🇺🇸 Description

This project contains a simple Java implementation for handling arrays, focusing on inserting elements while maintaining descending order.

The method inserirOrdenadoDecrescente shifts elements in the array to make space at a specific position (index).

⚙️ How it works
Receives:
An integer array (int[] lista)
A new value to insert (novoValor)
The index where the value should be inserted (index)
Shifts all elements to the right of the index one position forward
Returns the updated array

⚠️ Note:
The current method does not insert the value (novoValor), it only shifts the elements.

💻 Example usage
int[] lista = {100, 80, 60, 40, 20};

Lista obj = new Lista();
lista = obj.inserirOrdenadoDecrescente(lista, 50, 2);
🚀 Possible improvements
Automatically insert the value in the correct position
Validate index bounds
Resize the array if it is full
