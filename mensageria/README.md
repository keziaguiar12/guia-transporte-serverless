# Mensageria: fila de guias de transporte (Rota Vital)

Atividade individual 2 (Mensageria) · Infraestrutura de Software · ADS · CESAR School · 2026.2
Autora: Kezia de Aguiar Albuquerque

Comunicação assíncrona com fila compatível com o Amazon SQS: um **produtor** publica 20 pedidos de guia de transporte do Rota Vital (e um pedido inválido), e **consumidores** retiram cada mensagem, geram a guia e só então apagam a mensagem da fila.

- **Vídeo (até 3 min):** https://youtu.be/p0K5pfI66Z8
- **Evidências:** pasta [`evidencias/`](evidencias/)

## Caminho escolhido

**Caminho A: ElasticMQ local**, rodando no **GitHub Codespaces** (o mesmo Codespace da Atividade 1, que já tem Docker). Não usei conta na AWS nem cartão.

| Ferramenta | Versão |
| --- | --- |
| ElasticMQ (imagem `softwaremill/elasticmq-native`) | 1.7.1 |
| AWS CLI | 2.42.5 |
| Python | 3.14 (a do Codespace) |
| boto3 | 1.44.13 |

Além do pedido do enunciado, fiz o opcional da **fila de mensagens mortas (DLQ)**: a fila `guias` manda para a `guias-dlq` toda mensagem que falhar 3 vezes.

## Arquivos

```
consumidor.py   # retira até 10 mensagens por vez, gera a guia e só então apaga a mensagem
produtor.py     # publica 20 pedidos válidos (R-001 a R-020) e 1 inválido (sem requisicaoId)
redrive.json    # regra da DLQ: depois de 3 tentativas, a mensagem vai para guias-dlq
evidencias/     # prints dos comandos e das saídas
```

## Como rodar

São três terminais: um para a fila, um para os consumidores e um para o produtor. Comandos para Linux, Codespaces, Git Bash ou WSL, dentro da pasta `mensageria`.

**1. Instalar** (se ainda não tiver):

```bash
pip install boto3
curl -sL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
unzip -q /tmp/awscliv2.zip -d /tmp && sudo /tmp/aws/install
```

**2. Subir a fila** (terminal 1, fica rodando):

```bash
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```

**3. Criar as filas** (terminal 2): a `guias` com visibility timeout de 15 segundos e a `guias-dlq` ligada a ela.

```bash
export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
aws sqs create-queue --queue-name guias-dlq --endpoint-url http://localhost:9324
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://localhost:9324
aws sqs set-queue-attributes --queue-url http://localhost:9324/000000000000/guias \
  --attributes file://redrive.json --endpoint-url http://localhost:9324
```

Para repetir o teste sem a DLQ, como no enunciado, basta não rodar o `set-queue-attributes`.

**4. Consumidores** (um ou dois terminais, cada um mostra o seu PID):

```bash
python3 consumidor.py
```

**5. Produtor** (terminal 2):

```bash
python3 produtor.py
```

**6. Conferir a DLQ:**

```bash
aws sqs receive-message --queue-url http://localhost:9324/000000000000/guias-dlq \
  --attribute-names ApproximateReceiveCount --endpoint-url http://localhost:9324
```

Para recomeçar um teste do zero, esvazie a fila:

```bash
aws sqs purge-queue --queue-url http://localhost:9324/000000000000/guias --endpoint-url http://localhost:9324
```

## Resultados

**Teste 1: um consumidor, sem DLQ**

O consumidor (PID 6330) gerou as 20 guias, de `G-R-001` a `G-R-020`, em ordem. A mensagem inválida falhou e voltou para a fila a cada 15 segundos, com o `ApproximateReceiveCount` subindo (1, 2, 3).

**Teste 2: dois consumidores, sem DLQ**

| Consumidor (PID) | Guias | Total |
| --- | --- | --- |
| 12890 | R-002, 004, 006, 008, 010, 012, 013, 016, 018, 019 | 10 |
| 12938 | R-001, 003, 005, 007, 009, 011, 014, 015, 017, 020 | 10 |

Nenhuma guia repetida e nenhuma perdida. A mensagem inválida voltou a cada 15 segundos e trocou de consumidor: as tentativas 1, 2 e 4 caíram no 12938 e a 3 no 12890. Sem DLQ, ela continuou voltando (chegou a 16 tentativas enquanto eu configurava a DLQ).

**Teste 3: dois consumidores, com DLQ (`maxReceiveCount` 3)**

| Consumidor (PID) | Guias | Total |
| --- | --- | --- |
| 9604 | R-001, 003, 005, 007, 008, 010, 011, 017, 018, 019, 020 | 11 |
| 12985 | R-002, 004, 006, 009, 012, 013, 014, 015, 016 | 9 |

A mensagem inválida falhou 3 vezes (tentativa 1 no 12985, 2 no 9604, 3 no 12985) e depois parou de aparecer. Ela foi para a `guias-dlq`: o `receive-message` na DLQ devolveu o corpo `{"hospital": "H-Recife"}`.

## Respostas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?

Porque, se o consumidor apresentar algum erro durante o processamento, a mensagem ainda estará na fila. Assim, depois do visibility timeout, ela fica disponível novamente para outro consumidor tentar processar. Dessa forma, não corremos o risco de perder uma mensagem.

Se ela fosse apagada antes, caso o programa apresentasse um erro logo depois, a mensagem já teria sido excluída e a guia não seria gerada.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?

Nos dois testes com dois consumidores, as mensagens foram divididas quase igualmente: 10 e 10 no teste sem DLQ e 11 e 9 no teste com DLQ. Não houve nenhuma guia repetida ou perdida.

Já a ordem não foi mantida, pois os dois consumidores processaram mensagens ao mesmo tempo. Algumas guias acabaram sendo processadas em paralelo, como a R-013 e a R-014, cada uma por um consumidor.

Isso acontece porque as filas padrão do SQS não garantem a ordem das mensagens, apenas tentam manter a sequência (ordenação por "melhor esforço"). Para garantir a ordem, seria necessário utilizar uma fila FIFO.

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?

Isso exige que o consumidor seja idempotente, ou seja, mesmo que receba e processe a mesma mensagem mais de uma vez, o resultado precisa ser o mesmo de um único processamento, sem gerar guias duplicadas.

Uma forma de fazer isso é utilizar o requisicaoId como identificador único e verificar se aquela guia já foi gerada antes de criar outra. Também é possível fazer isso com uma restrição de chave única no banco de dados.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?

Quando o consumidor recebe uma mensagem, ela fica invisível na fila por 15 segundos. Como a mensagem inválida não era apagada, depois desse tempo ela voltava a ficar disponível para processamento, aumentando o ApproximateReceiveCount a cada tentativa. Em alguns casos, ela também acabava sendo recebida pelo outro consumidor.

Sem uma DLQ, essa mensagem continuaria voltando para a fila e sendo processada várias vezes. No teste sem DLQ, por exemplo, ela chegou a 16 tentativas.

A DLQ serve justamente para separar essas mensagens que apresentam erros repetidamente. Nesse caso, depois de 3 tentativas, elas são enviadas para outra fila, evitando que continuem consumindo processamento e permitindo que o problema seja analisado depois.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?

No processamento síncrono, o hospital faz a solicitação e precisa esperar a guia ser gerada para receber a resposta. É uma abordagem mais simples e permite um retorno imediato, mas depende de o serviço estar funcionando bem. Se ele estiver lento ou fora do ar, a solicitação pode falhar ou ficar travada. Além disso, muitos pedidos ao mesmo tempo podem sobrecarregar o serviço.

Já no processamento assíncrono, o hospital envia a solicitação para uma fila e não precisa esperar a guia ser gerada para continuar. A fila consegue absorver vários pedidos, permite novas tentativas em caso de erro e possibilita adicionar mais consumidores para dividir o processamento.

Por outro lado, não existe uma resposta imediata, então é necessário avisar o hospital quando a guia estiver pronta. Também é preciso lidar com a falta de garantia na ordem das mensagens, garantir que o consumidor seja idempotente e cuidar de uma infraestrutura um pouco mais complexa.

## Evidências

| Arquivo | O que mostra |
| --- | --- |
| `01-elasticmq-no-ar.png` | ElasticMQ 1.7.1 rodando, criando as filas e ligando a DLQ com `maxReceiveCount 3` |
| `02-aws-cli.png` | instalação e versão do AWS CLI |
| `03-fila-criada.png` | fila `guias` criada com `VisibilityTimeout` 15 |
| `04-um-consumidor.png` | produtor enviando 21 mensagens e um consumidor gerando as 20 guias, com a inválida voltando (1, 2, 3) |
| `05-dois-consumidores.png` | dois consumidores dividindo as guias (10 e 10) e a inválida voltando em ambos |
| `06-dlq-criada.png` | fila `guias-dlq` criada e o ARN dela |
| `07-filas-com-dlq.png` | filas recriadas com `VisibilityTimeout` 15 e `RedrivePolicy` para a DLQ |
| `08-dois-consumidores-com-dlq.png` | dois consumidores (11 e 9) e a inválida parando depois da 3ª tentativa |
| `09-mensagem-na-dlq.png` | a mensagem inválida dentro da `guias-dlq` |

## Uso de IA

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** ajuda para preparar o ambiente no Codespace (AWS CLI e boto3), configurar a DLQ no ElasticMQ, organizar os terminais e estruturar este README. O código do produtor e do consumidor é o do enunciado.
- **Como validei:** rodei cada comando e conferi as saídas, que estão nos prints da pasta `evidencias/`. As tabelas de resultados vêm dos meus próprios testes, e as respostas das perguntas foram escritas por mim.
