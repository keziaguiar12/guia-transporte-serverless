# Guia de transporte serverless (Rota Vital)

Atividade individual 1 (Serverless) · Infraestrutura de Software · ADS · CESAR School · 2026.2
Autora: Kezia de Aguiar Albuquerque

Função serverless que recebe uma requisição do Rota Vital e devolve a **guia de transporte** das bolsas. Ela é acionada de dois jeitos: por um **evento** no formato do API Gateway (`sam local invoke`) e por **HTTP** (`sam local start-api` + `curl`).

> **Atividade individual 2 (Mensageria):** está na pasta [`mensageria/`](mensageria/), com README, código e evidências próprios.

- **Vídeo (até 3 min):** https://youtu.be/RZh0mmXgpZw
- **Evidências:** pasta [`evidencias/`](evidencias/)

## Caminho escolhido

**Caminho A (AWS SAM CLI local)**, rodando no **GitHub Codespaces**.

O SAM precisa de Docker para simular o ambiente do Lambda. Como o computador que uso não permite instalar o Docker Desktop, rodei tudo num Codespace deste repositório, que já vem com Docker. Nada foi publicado na AWS e não precisei de conta nem de cartão.

| Ferramenta | Versão |
| --- | --- |
| AWS SAM CLI | 1.174.1 |
| Docker | 29.x (a que vem no Codespace) |
| Runtime da função | Python 3.12 (imagem oficial do Lambda, via Docker) |

O Python do Codespace é o 3.14, por isso compilo com `sam build --use-container`, que usa a imagem oficial do Python 3.12 do Lambda.

## Estrutura

```
hello_world/app.py      # a função (lambda_handler)
template.yaml           # rota POST /guias e Timeout
events/pedido.json      # evento de exemplo no formato do API Gateway
samconfig.toml          # configuração do SAM (warm_containers desligado, ver abaixo)
evidencias/             # prints dos comandos e das saídas
```

## Como rodar

Pré-requisitos: Docker e AWS SAM CLI (num Codespace, instale o SAM com os três comandos abaixo).

```bash
curl -L -o /tmp/sam.zip https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip
unzip -q /tmp/sam.zip -d /tmp/sam-installation
sudo /tmp/sam-installation/install
```

**1. Compilar**

```bash
sam build --use-container
```

**2. Invocar com evento** (rodar duas vezes e comparar os tempos)

```bash
time sam local invoke -e events/pedido.json
```

**3. Acionar por HTTP.** Num terminal, suba a API:

```bash
sam local start-api                            # sem reaproveitar o ambiente
sam local start-api --warm-containers LAZY     # reaproveitando o ambiente
```

Em outro terminal, chame três vezes e observe `invocacaoNesteAmbiente`:

```bash
curl -s -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" \
  -d '{"requisicaoId":"R-002","hospital":"H-Caruaru"}'; echo
```

**4. Tempo limite.** Com a API no ar:

```bash
time curl -s -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" \
  -d '{"requisicaoId":"R-003","demorar":true}'; echo
```

Com `Timeout: 3` no `template.yaml`, a função é interrompida. Para o teste com 10 segundos, troque para `Timeout: 10`, rode `sam build --use-container` e suba a API de novo.

## Resultados

**Invocação com evento** (`sam local invoke`)

| Invocação | Duration (REPORT) | Tempo total (`real`) | Observação |
| --- | --- | --- | --- |
| 1ª | 46,70 ms | 16,9 s | baixou e montou a imagem do Lambda (`Local image was not found`) |
| 2ª | 63,67 ms | 2,9 s | imagem já pronta; resposta 201 com `G-R-001` |
| 3ª | 47,43 ms | 2,8 s | resposta 201 com `G-R-001` |

Nas invocações com `sam local invoke`, `invocacaoNesteAmbiente` foi sempre **1**, porque cada chamada sobe um ambiente novo.

**Chamadas por HTTP** (`invocacaoNesteAmbiente` em três chamadas seguidas)

| Modo | Resultado |
| --- | --- |
| `sam local start-api` (sem reaproveitamento) | 1, 1, 1 |
| `sam local start-api --warm-containers LAZY` | 1, 2, 3 |

**Tempo limite** (`"demorar": true`, a função dorme 5 s)

| Timeout | Resultado |
| --- | --- |
| 3 s | `Function 'HelloWorldFunction' timed out after 3 seconds`; o cliente recebeu `502` com `{"message":"Internal server error"}` depois de 3,1 s; cobrado: 3000 ms |
| 10 s | `201` com a guia `G-R-003` depois de 5,7 s |

## Respostas

### 1. Por que a primeira invocação demorou mais que a segunda? O que acontece na fase de Init?

A primeira execução levou 16,9 segundos, enquanto as outras levaram cerca de 2,8 segundos. Isso aconteceu porque, na primeira vez, o SAM precisou baixar e montar a imagem. Na fase de Init, o Lambda prepara o ambiente, carrega o código, inicia o Python e executa os comandos que estão fora do handler. Quando o ambiente é reutilizado, essa etapa não precisa acontecer novamente. No meu teste com `sam local invoke`, até a segunda chamada criou um ambiente novo (o contador ficou em 1), então a maior diferença veio do download da imagem.

### 2. O que o campo `invocacaoNesteAmbiente` mostrou com e sem `--warm-containers`? O que isso diz sobre guardar estado numa variável global?

Sem o `--warm-containers`, o resultado foi 1, 1, 1, enquanto com o modo LAZY foi 1, 2, 3. Isso mostra que, quando o ambiente é reutilizado, a variável global mantém seu valor, mas não podemos depender disso, já que o Lambda pode criar e encerrar ambientes a qualquer momento. Por isso, informações importantes devem ser armazenadas em um banco de dados, como o PostgreSQL utilizado no Rota Vital, e não apenas na memória da função.

### 3. O que aconteceu com `demorar = true`? Qual é o tempo máximo de uma execução no Lambda, e o que fazer com um trabalho mais longo?

A função foi interrompida após 3 segundos, retornando erro 502 e a mensagem de timeout, mas mesmo assim os 3 segundos foram cobrados. No AWS Lambda, o tempo máximo de execução é de 15 minutos (900 segundos). Por isso, tarefas mais demoradas precisam ser divididas em etapas, enviadas para uma fila de processamento ou executadas em um contêiner ou servidor convencional.

### 4. Quanto custam um milhão de execuções com 128 MB e 100 ms?

Preços de us-east-1 da aula: US$ 0,20 por milhão de requisições e US$ 0,0000166667 por GB-s.

```
Requisições: 1.000.000 × (US$ 0,20 / 1.000.000)       = US$ 0,20
Memória:     128 MB = 128 / 1024 GB                    = 0,125 GB
Tempo:       100 ms                                    = 0,1 s
GB-s:        1.000.000 × 0,1 s × 0,125 GB              = 12.500 GB-s
Computação:  12.500 GB-s × US$ 0,0000166667            = US$ 0,2083
Total:       US$ 0,20 + US$ 0,2083                     ≈ US$ 0,41
```

O custo estimado é de aproximadamente US$ 0,41. É um valor baixo para esse volume de execuções e, neste caso, ficaria inteiro dentro da faixa gratuita da AWS, que oferece 1 milhão de requisições e 400 mil GB-s por mês.

### 5. Em que parte do Rota Vital uma função assim faria sentido, e em qual não faria?

A emissão da guia no momento em que a transferência é realizada é um bom exemplo de uso do Lambda. É uma tarefa rápida, sem necessidade de manter estado e que pode ser executada a partir de um evento. Inclusive, essa possibilidade já havia sido apontada pela equipe no planejamento de arquitetura do projeto.

Já o fluxo principal de atendimento e estoque não seria uma boa escolha, pois depende diretamente do banco de dados e de transações. O cold start poderia atrasar um atendimento urgente, e várias funções abrindo conexões ao mesmo tempo poderiam sobrecarregar o PostgreSQL. Esse problema é parecido com o do cenário de carga alta do planejamento da equipe, em que 80 conexões já estouram um PostgreSQL pequeno.

## Dificuldades encontradas

- **Corpo do evento em base64.** O `sam local generate-event` (versão 1.174.1) gravou o `body` do evento em base64, com `"isBase64Encoded": true`. Como o código lê o JSON direto (`json.loads(event.get("body"))`), a primeira invocação deu `JSONDecodeError`. Corrigi o evento, deixando o `body` como JSON e `isBase64Encoded` como `false`, que é como o API Gateway entrega um JSON comum. O código da função ficou igual ao do enunciado.
- **Ambiente reaproveitado sem eu pedir.** O `samconfig.toml` gerado pelo `sam init` já vinha com `warm_containers = "EAGER"`, então o `sam local start-api` sem opção também deu 1, 2, 3. Comentei essas linhas para conseguir comparar os dois modos.
- **Versão do Python.** O Codespace tem Python 3.14, e a função usa 3.12. Resolvi compilando dentro do contêiner (`sam build --use-container`).

## Evidências

| Arquivo | O que mostra |
| --- | --- |
| `01-versoes.png` | `sam --version`, `python3 --version` e `docker --version` |
| `02-sam-init.png` | projeto criado (Hello World, python3.12, zip) |
| `03-template-e-codigo.png` | rota `/guias` com `post`, `Timeout: 3` e o `app.py` |
| `04-build.png` | evento gerado e `sam build --use-container` com sucesso |
| `05-invoke-erro-base64.png` | primeiras invocações: imagem baixada (16,9 s) e erro do body em base64 |
| `06-invoke-1.png` e `07-invoke-2.png` | evento corrigido e duas invocações com resposta 201 e os tempos |
| `08-start-api-eager-do-samconfig.png` | `start-api` sem opção já reaproveitando o ambiente (1, 2, 3), por causa do `samconfig.toml` |
| `09-samconfig-warm-desligado.png` | linhas `warm_containers` desligadas no `samconfig.toml` |
| `10-http-sem-reaproveitamento.png` | três chamadas sem reaproveitamento: 1, 1, 1 |
| `11-http-warm-lazy.png` | três chamadas com `--warm-containers LAZY`: 1, 2, 3 |
| `12-timeout-3s.png` | `demorar: true` com Timeout 3: erro 502 e log `timed out after 3 seconds` |
| `13-timeout-10s.png` | Timeout trocado para 10, novo build e resposta 201 em 5,7 s |

## Uso de IA

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** ajuda para preparar o ambiente (instalar o SAM no Codespace), entender e corrigir os erros do evento em base64 e do `samconfig.toml`, e organizar a estrutura deste README. O código da função é o do enunciado.
- **Como validei:** rodei cada comando e conferi as saídas, que estão nos prints da pasta `evidencias/`. Refiz a conta de custo da pergunta 4. As respostas das perguntas foram escritas por mim, a partir dos testes que fiz.
