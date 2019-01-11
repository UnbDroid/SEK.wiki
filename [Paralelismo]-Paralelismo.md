Como o NXT suporta multiencadeamento, uma tarefa no NXC corresponde diretamente a um encadeamento NXT.
## Tarefas

## Motivação

## Quando Usar

## Cuidados

As tarefas são definidas usando a palavra-chave task com a sintaxe mostrada no exemplo de código abaixo.

O nome da tarefa pode ser qualquer identificador legal. Um programa deve sempre ter pelo menos uma tarefa - chamada "main" - que é iniciada sempre que o programa é executado. O corpo de uma tarefa consiste em uma lista de instruções.

Você pode iniciar e interromper tarefas com as instruções start e stop, que são discutidas abaixo. No entanto, o principal mecanismo para iniciar tarefas dependentes é agendá-las com a função Precedes ou a função Follows API.

A função da API StopAllTasks interrompe todas as tarefas atualmente em execução. Você também pode interromper todas as tarefas usando a função Parar. Uma tarefa pode parar a si mesma por meio da função ExitTo. Finalmente, uma tarefa se interromperá simplesmente alcançando o final de seu corpo.

No exemplo de código abaixo, a tarefa principal agenda uma tarefa de música, uma tarefa de movimento e uma tarefa de controlador antes de sair e permitir que essas três tarefas comecem a executar simultaneamente. A tarefa do controlador aguarda dez segundos antes de interromper a tarefa de música e aguarda outros cinco segundos antes de interromper todas as tarefas para encerrar o programa.