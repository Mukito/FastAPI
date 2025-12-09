# Assincronismo
Em Python, e por consequência no **FastAPI**, é crucial para alcançar alto desempenho, 
pois permite que o programa realize outras tarefas enquanto espera por operações lentas (como I/O de rede, 
acesso a disco, ou chamadas de API). 
O FastAPI é construído sobre o ASGI (Asynchronous Server Gateway Interface) e utiliza a biblioteca nativa de Python, 
asyncio, para gerenciar essas operações através de corrotinas.

Os dois pilares para trabalhar com assincronismo são as palavras-chave `async` e `await`.

-----------------------------------------------------------------
### 🔑 `async` e `await`
1. `async` **(Asynchronous)**
O `async` é usado para declarar uma função como uma corrotina. Uma corrotina é uma função que pode ser pausada e retomada.
Quando uma função é declarada com `async def`, ela não executa o código imediatamente quando chamada; em vez disso, retorna um objeto corrotina.

 * O que é: Uma palavra-chave usada antes de def para definir uma função assíncrona.
 * O que faz: Transforma a função em uma corrotina, sinalizando que ela pode conter pontos de "pausa" (onde o await será usado) e pode ceder o controle de volta ao loop de eventos.

2. `await` **(Aguardar)**
O await é usado dentro de uma função async para pausar a execução da corrotina até que uma operação assíncrona (como uma chamada de rede ou a leitura de um arquivo) seja concluída.

O que é: Uma palavra-chave que só pode ser usada dentro de funções async.

O que faz: Pausa a corrotina atual e libera o loop de eventos para executar outras tarefas. Quando a operação assíncrona for concluída, a corrotina é retomada exatamente a partir do ponto em que parou com o resultado da operação.

🏃 Corrotinas (Coroutines)
As corrotinas são o cerne da programação assíncrona em Python.

Definição: Uma função definida com async def que pode ser suspensa e retomada.

Funcionamento: Diferente das threads tradicionais (que consomem muitos recursos e exigem locks para evitar problemas de concorrência), as corrotinas são baseadas em single-thread (loop de eventos) e usam troca cooperativa de tarefas. Uma corrotina só cede o controle quando encontra um await, garantindo um switching eficiente e de baixo custo.
