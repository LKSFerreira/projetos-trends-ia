# Relatório de Execução - P0: Primeiro Fluxo com LLM

Relatório técnico objetivo da construção, validação e evolução do **P0** (orientação de opções do menu administrativo do LK SiGER via LLM).

## 1. Evolução por nível

- **Nível Básico (`p0-basico`):** construção do primeiro fluxo funcional em Python enviando uma dúvida textual ao LLM institucional (via túnel Cloudflare + SSH no portal Devel) e exibindo a orientação no terminal, com `.env.example`, `.gitignore` e `README.md` inicial.
- **Nível Intermediário (`p0-intermediario`, integrado via PR #1):** modularização entre interface CLI (`src/app.py`), cliente HTTP (`src/client.py`), montagem de contexto/prompt (`src/contexto_prompt.py`) e gerenciamento do túnel (`src/tunel_devel.py`); laço de conversa contínua no terminal; validação local de configurações antes da rede; tratamento padronizado de códigos HTTP (`401`, `403`, `404`, `429`, `500`, `502`, `503`, `504`), timeout, erro de conexão, JSON inválido e resposta vazia; suíte de testes simulados offline (`pytest`) e correção de entrada no Git Bash após passphrase SSH.
- **Nível Avançado (`p0-avancado`):** parametrização externa dos controles de geração (`LLM_MAX_TOKENS` -> `options.num_predict` e `LLM_TEMPERATURE` -> `options.temperature`) via `.env` sem alterar o núcleo da aplicação; adição de registros operacionais (`logging`) com modelo, status HTTP e latência sem expor perguntas, respostas ou credenciais (validado com `caplog`); documentação da versão do Python e bibliotecas principais; e validação em ambiente virtual limpo (`.venv` criada do zero seguindo o `README.md`, 41/41 testes aprovados).

## 2. Decisões principais

1. **Acesso ao LLM institucional via container ponte (Cloudflare Tunnel + SSH) no Devel**
   - **Alternativa considerada:** usar uma chave de API externa (como provedores pagos ou Free Tier de terceiros).
   - **Justificativa:** priorizar a infraestrutura institucional disponibilizada pelo programa TrendsIA mantendo o desenvolvimento local na máquina do desenvolvedor. A solução foi documentada para a turma em artigo técnico no fórum do P0, mantendo também suporte opcional a `LLM_API_KEY` (`Authorization: Bearer`) para compatibilidade com outros provedores.
2. **Isolamento da montagem da solicitação (`src/contexto_prompt.py`) e validação local no cliente (`src/client.py`)**
   - **Alternativa considerada:** montar o dicionário JSON diretamente dentro da função que faz o `requests.post` e deixar o servidor rejeitar parâmetros inválidos.
   - **Justificativa:** separar a preparação do payload permite testar a lógica de forma pura e determinística, além de falhar rápido com mensagem clara quando `LLM_API_URL`, `LLM_TIMEOUT_SECONDS`, `LLM_MAX_TOKENS` ou `LLM_TEMPERATURE` estiverem incorretos, evitando chamadas de rede desnecessárias.
3. **Suíte de testes 100% offline com `pytest` e `monkeypatch`**
   - **Alternativa considerada:** executar testes automatizados diretamente contra o endpoint real do LLM.
   - **Justificativa:** chamadas reais introduzem latência, instabilidade de rede e respostas não determinísticas. Simular `requests.post` e variáveis de ambiente garante execução em menos de 3 segundos e cobertura reproduzível de cenários difíceis de provocar ao vivo (HTTP 401, 429, 502, timeout, JSON malformado).
4. **Logs operacionais restritos a metadados (sem texto do usuário ou segredos)**
   - **Alternativa considerada:** registrar o payload completo ou o texto das perguntas/respostas para facilitar depuração.
   - **Justificativa:** gravar entradas de usuários ou cabeçalhos HTTP em log cria risco de exposição de dados pessoais (LGPD) e credenciais. Registrar apenas modelo, tamanho em caracteres, status HTTP e latência em milissegundos oferece visibilidade operacional com segurança.

## 3. Testes e resultados

| Teste                                                   | Entrada ou situação                                                                               | Resultado esperado                                                                      | Resultado obtido                                                               |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Entrada válida (real no Devel)                          | `"Preciso encontrar um pedido aguardando atendimento e consultar seus detalhes."`                 | Orientar sobre **Buscar pedido** (com protocolo) e **Fila operacional** (sem protocolo) | Aprovado: modelo `qwen3.5:9b-q4_K_M` apresentou ambos os caminhos corretamente |
| Fora de escopo (real no Devel)                          | `"Como faço para cancelar um pedido?"`                                                            | Informar que não há opção adequada no contexto, sem inventar funcionalidade             | Aprovado: modelo recusou inventar caminho de cancelamento                      |
| Entrada vazia (CLI)                                     | Usuário pressiona Enter sem texto                                                                 | Impedir envio e exibir aviso orientativo                                                | Aprovado: exibido `"Aviso: O prompt não pode ser vazio."` sem chamar a API     |
| Credencial / configuração ausente ou inválida (offline) | `HOST_API_LLM_INTERNO` vazio, `LLM_API_URL` inválida, `LLM_MAX_TOKENS=abc`, `LLM_TEMPERATURE=2.5` | Falhar localmente com mensagem amigável sem abrir conexão HTTP                          | Aprovado (`tests/test_client.py`)                                              |
| Credencial inválida / recusa HTTP (offline)             | Resposta simulada com HTTP `401`, `403`, `404`, `500`, `502`, `503`                               | Encerramento controlado com mensagem amigável em português                              | Aprovado (`tests/test_client.py`)                                              |
| Falha de comunicação e timeout (offline)                | Exceções `ConnectionError` e `Timeout` simuladas                                                  | Mensagem compreensível sem expor stack trace ao usuário                                 | Aprovado (`tests/test_client.py`)                                              |
| Parâmetros de geração via `.env` (offline)              | `LLM_MAX_TOKENS=256` e `LLM_TEMPERATURE=0.3`                                                      | Envio de `options: {"num_predict": 256, "temperature": 0.3}` no JSON                    | Aprovado (`tests/test_client.py`)                                              |
| Proteção de dados nos logs (offline)                    | Prompt com CPF fictício + `LLM_API_KEY` configurada                                               | Log contém modelo, status e latência; não contém prompt, resposta nem chave             | Aprovado via `caplog` (`tests/test_client.py`)                                 |
| Ambiente limpo (`.venv` nova)                           | Instalação de `requirements.txt` em `.venv` recriada com Python `3.14.10` + `python -m pytest -v` | Instalação sem erros e suíte verde                                                      | Aprovado: 41/41 testes aprovados em 2,31s                                      |

## 4. Falhas e limitações

1. **Entrada invisível no Git Bash (Windows) após prompt de passphrase SSH**
   - **O que aconteceu:** ao abrir o túnel SSH e a aplicação no mesmo terminal (`MINGW64`), o campo `>` deixava de exibir o texto digitado.
   - **Como foi identificado:** reproduzido em teste manual de execução integrada via `exec_app.py`.
   - **Como foi tratado:** adicionado `-n` ao comando `ssh` para não disputar `stdin` com `input()` e restauração com `stty sane` em ambientes `MSYSTEM` (commit `5cc6d2b`), além de documentar o contorno com dois terminais no `README.md`.
2. **Erro HTTP `502 Bad Gateway` intermitente no portal Devel**
   - **O que aconteceu:** em teste de clone limpo, duas chamadas seguidas retornaram HTTP 502 antes de estabilizar.
   - **Como foi identificado:** observado durante validação manual contra o contêiner no Devel.
   - **Como foi tratado / por que permanece:** mapeado com mensagem clara em `MENSAGENS_STATUS_HTTP` e documentado passo a passo de reinício do contêiner no `README.md`. Permanece como dependência externa da infraestrutura do túnel/portal.
3. **Permissão herdada de chave privada SSH no Windows (`UNPROTECTED PRIVATE KEY FILE`)**
   - **O que aconteceu:** ao copiar a chave privada para outra pasta, o OpenSSH recusou a conexão por permissões herdadas.
   - **Como foi identificado:** ao reproduzir o ambiente em outro diretório.
   - **Como foi tratado:** documentado o comando exato de `icacls.exe` no `README.md`.
4. **Limitações de escopo conhecidas**
   - A aplicação é exclusivamente CLI, não consulta pedidos reais nem executa ações no LK SiGER, e depende da verificação TLS desativada (`LLM_VERIFICAR_TLS=false`) especificamente no túnel institucional do Devel devido ao certificado interno do serviço.

## 5. Uso de IA no desenvolvimento

Todo o projeto (do Nível Básico ao Avançado) foi desenvolvido de forma assistida por IA, com o autor conduzindo as decisões técnicas, a revisão e a validação em cada etapa.

- **Ferramenta utilizada:** assistentes de IA integrados ao ambiente de desenvolvimento (IDE agêntica).
- **Tarefas delegadas:** apoio contínuo na estruturação do código em Python (CLI, cliente HTTP REST, montagem de contexto e automação do túnel Devel), tratamento de erros e validação de configurações, construção da suíte de testes unitários offline com `pytest`/`monkeypatch`, adição de logs seguros e revisão da documentação.
- **Resultado aproveitado:** modularização da aplicação, cobertura de 41 testes offline reproduzíveis (incluindo cenários de erro HTTP, rede, configuração inválida e proteção de logs) e documentação estruturada para reprodução em ambiente limpo.
- **Correções e alterações realizadas pelo autor:** direcionamento das decisões de arquitetura e escopo, revisão dos diffs antes dos commits, ajustes no comportamento do túnel e da entrada no terminal (Git Bash), padronização de mensagens técnicas de commit e controle para manter a solução simples e aderente ao problema.
- **Forma de verificação:** leitura e revisão dos arquivos modificados e do `git diff` antes de cada commit, execução da suíte `pytest` em ambiente virtual limpo e testes manuais de execução no terminal.

## 6. Reflexão final

- **Principal aprendizado:** transformar um script simples de chamada a LLM em uma entrega pequena, mas tecnicamente completa, depende tanto de engenharia de software básica (separação de responsabilidades, configuração externa, logs seguros, testes determinísticos e documentação reproduzível) quanto da integração com o modelo em si.
- **Competência mais desenvolvida:** integração resiliente com APIs REST e construção de testes automatizados offline (C03 e C04), garantindo que falhas previsíveis sejam tratadas sem expor segredos e que terceiros consigam reproduzir o ambiente.
- **Aspecto a aprimorar:** estruturar desde o início o registro contínuo de experimentos e evidências (sem depender de recomposição posterior) e aprofundar critérios objetivos de avaliação da qualidade das respostas geradas pelo modelo nos próximos projetos (P1 e P2).
