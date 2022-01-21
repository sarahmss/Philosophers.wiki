
Thread é um pedaço de um processo capaz de executar determinadas tarefas
Como se fosse um subsistema ou subconjunto
No contexto de microprocessadores, elas podem ser definidas como  a capacidade de encadeamento de instruções que podem ser executadas simultaneamente.
Em um sistema operacional as aplicações são executadas atraves de processos. As aplicações são carregadas na memoria e aquilo vira um processo. um processo nada mais é do que um conjunto de instruções, dados e status. quando um programa vai para memoria ele se torna um processo. Quando um processo é criado ele precisa de ao menos um Thread (menor unidade de processamento) que se comunica com a CPU ja que o processo é um recurso organizacional de dados. os recursos do sistema são alocados para o processo mas o thread que de fato se comunica com o cpu. 
 1. Executar uma tarefa de cada vez, enfileirando as tarefas e so terminando as finalizadas
 2. Escalonar e definir prioridades de que tarefa sera executada entregando conforme for teminando: concorrencia com single core
 3. adicionar nucleos e processas tarefas de forma paralela: paralelismo ->fazer
 4. quando duas ou mais threads podem ser executadas simultaneamente intercalando as execuções no caso do single core: concorrencia ->lidar

![image](https://user-images.githubusercontent.com/62228465/150436500-dd03dbdb-48c4-4823-aec0-24173792d252.png)

Quando duas ou mais threads podem iniciar executar e concluir em tempos sobrepostos, intercalando as execuções no caso do single core, ou na decomposição simultanea de uma tarefa (paralelismo virtual) em mult cores

se o thread depende de outro para ser executado a velocidade independe do paralelismo e do numero de cores, é como se estivesse em um ambiente single core e então alguns substerfugios podem ser utilizados, tais como sincronismo de processos e:

 * Semaforo: é basicamente a indicação de que um recurso esta sendo utilizado, geralmente se utiliza semaforos em situações na qual um programa tem muitas threads funcionando mas possui algum recurso que so pode ser utilizado por uma thread por vez. 

Thread safe: codigo que funciona independe de existirem muitos threads sendo executados simultaneamente.

 * Deadlock: quando dois processos tentam acessar o mesmo recurso -> um processo bloqueia o outro enquanto espera a liberação do recurso

 * Starvation: quando uma thread espera a resposta de outra que pode ter sido bloqueada


