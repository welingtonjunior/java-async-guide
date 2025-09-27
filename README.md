# Guia Completo de Programação Assíncrona em Java

## Introdução
A programação assíncrona em Java permite executar tarefas de forma concorrente, sem bloquear a thread principal, aumentando a performance e a responsividade das aplicações. É essencial em cenários que envolvem I/O, chamadas de rede, ou processamento paralelo de dados.

---

## 1. Conceitos Fundamentais

### Concorrência vs Paralelismo vs Assincronia
- **Concorrência**: várias tarefas progridem ao mesmo tempo, compartilhando recursos.
- **Paralelismo**: tarefas realmente executadas simultaneamente em múltiplos núcleos.
- **Assincronia**: execução de operações que não bloqueiam o fluxo principal enquanto aguardam o resultado.

### Threads
- Unidade básica de execução em Java.
- Criadas manualmente via `Thread` ou `Runnable`.
- Exemplo:
```java
new Thread(() -> System.out.println("Rodando em thread separada")).start();
```

---

## 2. ExecutorService

O `ExecutorService` é uma abstração para gerenciar pools de threads.

```java
ExecutorService executor = Executors.newFixedThreadPool(2);
executor.submit(() -> {
    System.out.println("Executando em pool de threads");
});
executor.shutdown();
```

Benefícios:
- Reuso de threads.
- Melhor controle sobre concorrência.
- Evita sobrecarga de criação de threads.

---

## 3. Future e Callable

### Future
Permite representar o resultado de uma computação assíncrona.

```java
ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(() -> {
    Thread.sleep(1000);
    return 42;
});
System.out.println("Resultado: " + future.get()); // bloqueia até receber
executor.shutdown();
```

### Limitação
- O método `get()` bloqueia a thread até o resultado estar disponível.

---

## 4. CompletableFuture

Mais poderoso que `Future`, suporta programação funcional e composição de tarefas.

### Criação
```java
CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
    System.out.println("Executando tarefa assíncrona");
});
```

### Composição de Tarefas
```java
CompletableFuture<Integer> future = CompletableFuture.supplyAsync(() -> 10)
    .thenApply(x -> x * 2)
    .thenApply(x -> x + 5);

future.thenAccept(System.out::println);
```

### Tratamento de Exceções
```java
CompletableFuture<Integer> future = CompletableFuture.supplyAsync(() -> {
    if (true) throw new RuntimeException("Erro!");
    return 1;
}).exceptionally(ex -> {
    System.out.println("Tratado: " + ex.getMessage());
    return 0;
});
```

---

## 5. Programação Reativa em Java

### Streams Paralelos
```java
List<Integer> lista = Arrays.asList(1,2,3,4,5);
lista.parallelStream()
     .map(n -> n * 2)
     .forEach(System.out::println);
```

### RxJava e Project Reactor
- **RxJava**: biblioteca baseada em observables.
- **Project Reactor**: usada em aplicações Spring WebFlux.

Exemplo com Reactor:
```java
Flux.just(1, 2, 3, 4, 5)
    .map(i -> i * 2)
    .subscribe(System.out::println);
```

---

## 6. Boas Práticas

- Evite criar threads manualmente; prefira `ExecutorService` ou `CompletableFuture`.
- Sempre finalize executores com `shutdown()`.
- Trate exceções corretamente em tarefas assíncronas.
- Evite bloquear (`get()`, `join()`) quando possível.
- Monitore o uso de recursos para evitar *thread starvation*.

---

## 7. Armadilhas Comuns

- Deadlocks: quando threads ficam esperando recursos entre si.
- Race conditions: quando múltiplas threads acessam recursos sem sincronização.
- Excesso de threads: pode degradar a performance.

---

## 8. Recursos para Estudo

- Livro: *Java Concurrency in Practice* - Brian Goetz.
- Documentação oficial do [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html).
- Guia oficial do [Project Reactor](https://projectreactor.io/).
- Spring WebFlux (programação reativa no Spring).

---

## Conclusão
A programação assíncrona em Java é fundamental para aplicações modernas e escaláveis. Desde o uso básico de `ExecutorService` até o paradigma reativo com Reactor, dominar essas técnicas permite criar sistemas mais eficientes e responsivos.
