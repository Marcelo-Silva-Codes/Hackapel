# Hackapel API — Estoque, Avisos, Eventos e Notas Fiscais

API REST em **Java 21 + Spring Boot** com persistência no **PostgreSQL** (`hackapel_db`) para controle de materiais, eventos climáticos, alertas de reposição e entrada de insumos via nota fiscal.

## Resumo da API

Este back-end centraliza os dados operacionais do sistema para a Defesa Civil de Pelotas:
* Gerencia o saldo e o estoque mínimo dos materiais, disparando alertas automáticos quando um item chega ao limite mínimo ou fica abaixo dele.
* Registra eventos climáticos e permite encerrar ocorrências quando a situação passa.
* Recebe sugestões de compra (inclusive de IA local/simulação) e permite marcar avisos como resolvidos.
* Processa arquivos de nota fiscal em **duas etapas**: primeiro extrai uma prévia dos itens com IA sem mexer no estoque, e só soma as quantidades quando o gestor confirma.

---

## Como rodar localmente

1. **Banco de dados:** garanta que o PostgreSQL está rodando com o banco `hackapel_db` configurado no `application.properties` / `application.yml`.
2. **Variáveis de ambiente (quando usar IA):**
   * `GEMINI_API_KEY`: sua chave da API do Gemini (se não estiver definida, o sistema mantém funcionamento com fallback/aviso sem derrubar a requisição).
   * `GEMINI_MODEL`: modelo configurado (ex.: `gemini-2.5-flash-lite` ou `gemini-3.5-flash-lite`).
3. **Subir a aplicação:**
   * Rode a classe principal `ApiApplication` pela IDE (IntelliJ) ou via terminal (`./mvnw spring-boot:run` ou `./gradlew bootRun`).
4. **Base URL:** `http://localhost:8080/api` (CORS liberado com `@CrossOrigin(origins = "*")`).

---

## Endpoints e como cada um funciona

### Materiais (`/api/materiais`)
* **`POST /api/materiais`** (`201 Created`) — Cadastra um material novo ou atualiza um já existente pelo nome. Espera JSON com `nome`, `unidade`, `quantidadeAtual` e `estoqueMinimo`.
* **`GET /api/materiais`** — Retorna a lista completa de materiais cadastrados no estoque.
* **`GET /api/materiais/{id}`** — Busca os dados de um material específico pelo `id` (retorna `404` se não existir).
* **`PUT /api/materiais/{id}`** — Atualiza os campos de um material existente pelo `id` e reavalia se ele entrou em estoque baixo.
* **`PATCH /api/materiais/{id}/movimentar`** — Faz entrada ou saída rápida no saldo sem permitir que fique negativo. Espera JSON com `deltaQuantidade` (ex.: `-1` para saída, `1` para entrada; não aceita `0`).
* **`DELETE /api/materiais/{id}`** — Remove um material do banco pelo `id` (retorna `204 No Content`).

### Eventos Climáticos (`/api/eventos`)
* **`POST /api/eventos`** (`201 Created`) — Registra uma ocorrência climática (ex.: chuva, vento, nível da lagoa, número de chamados e se é dado simulado).
* **`GET /api/eventos`** — Lista os eventos climáticos registrados.
* **`PATCH /api/eventos/{id}/encerrar`** — Marca o evento indicado por `id` como encerrado (`encerrado = true`).

### Avisos de Compra (`/api/avisos`)
* **`POST /api/avisos/ia-local`** (`201 Created`) — Registra um aviso/sugestão de compra vindo de um módulo externo ou simulação (recebe material, quantidade sugerida, faixa mínima/máxima e mensagem).
* **`GET /api/avisos?apenasAbertos=false`** — Lista os avisos de compra; passe `?apenasAbertos=true` para trazer apenas os pendentes (`resolvido = false`).
* **`PATCH /api/avisos/{id}/resolver`** — Marca o aviso informado por `id` como resolvido (`resolvido = true`).

### Notas Fiscais (`/api/notas-fiscais`)
* **`POST /api/notas-fiscais/extrair`** — Recebe o arquivo da nota em `multipart/form-data` no campo `arquivo` (ex.: `.xml`, `.csv`, `.txt`) e retorna a prévia dos itens extraídos **sem alterar o estoque**.
* **`POST /api/notas-fiscais/confirmar`** — Recebe a lista `itensConfirmados` (após revisão do gestor) e **soma** as quantidades no saldo atual dos materiais no estoque.