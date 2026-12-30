# Testes feitos no marketplace

O sistema foi gerado por IA. Os testes serviram para ver se as proteções que ela
escreveu funcionavam e o que acontecia sem elas.

Para cada ataque, o procedimento foi o mesmo: ligar a variável da falha no `.env`,
reiniciar o servidor, atacar, anotar o resultado, desligar a variável e tentar de
novo. Os resultados foram conferidos outra vez em dezembro de 2026, depois da troca
do front.

Os prints da pasta `prints/` são de outubro e mostram o visual antigo da loja. Os da
pasta `docs/telas/` são de dezembro, com o visual atual. Os dois conjuntos foram
tirados por script, repetindo os ataques no navegador.

## SQL Injection no login

Variável: `VULN_SQL_INJECTION=true`

O campo de e-mail é do tipo `email`, e o navegador recusa o payload. Isso se resolve
trocando o tipo para `text` no DevTools. Com qualquer senha, o e-mail usado foi:

```
' OR '1'='1' -- 
```

(com um espaço no fim). A versão com `#`, que aparece no print, também funciona.

A consulta era montada juntando texto, então o `OR '1'='1'` tornava a condição sempre
verdadeira e o resto virava comentário. O banco devolvia o primeiro usuário da tabela,
que é o administrador.

No modo normal a consulta é parametrizada e o login responde 401. Um dos prints desse
teste ([14](../prints/14-op-sqli-bloqueado-seguro.png)) mostra 429 em vez de 401: o
limite de tentativas já tinha sido atingido pelos testes anteriores.

Prints: [payload](../prints/15-ataque-sqli-login-payload.png),
[conta do administrador aberta](../prints/16-ataque-sqli-logado-como-admin.png)

## SQL Injection na busca

Variável: `VULN_SQL_INJECTION=true`

Na busca de produtos:

```
' UNION SELECT 1,email,senha_hash,4,5,6,7,8 FROM usuarios -- 
```

A consulta original tem oito colunas, por isso o `SELECT` também precisa de oito. Os
e-mails aparecem no meio do catálogo, como se fossem nomes de produtos. O hash vai na
descrição, que o catálogo atual não mostra. Para vê-lo, basta trocar as duas colunas
de lugar: `SELECT 1,senha_hash,email,...`.

Print: [e-mails no catálogo](telas/ataque-sqli-busca.png)

No modo normal o texto inteiro é tratado como termo de busca e nada é encontrado.

## XSS nas avaliações

Variável: `VULN_XSS=true`

Com um usuário logado, o comentário da avaliação levou HTML e JavaScript:

```html
<div style="background:red">...</div><img src=x onerror="document.title='XSS!'">
```

O HTML ficou salvo e aparece para todo mundo que abre o produto. O JavaScript não
rodou: a política de segurança de conteúdo (CSP) continua ativa mesmo com a variável
ligada e bloqueia scripts escritos direto na página. O título da aba não mudou, e o
console do navegador mostra o bloqueio.

Ou seja, o texto "XSS EXECUTADO" do print é só o conteúdo injetado. A falha existe e
permite alterar a página, mas a segunda camada impediu a execução do script.

No modo normal, o comentário aparece como texto, com as tags visíveis.

Print: [avaliação com HTML injetado](../prints/17-ataque-xss-armazenado.png)

## Pedido de outro cliente (IDOR)

Variável: `VULN_IDOR=true`

O pedido 1 é da Maria. Com a conta do Carlos, bastou digitar `/pedidos/1` na barra de
endereço para ver o nome, o endereço e o final do cartão dela.

No modo normal o servidor confere de quem é o pedido, responde 403 e registra a
tentativa na tabela de auditoria.

Print: [Carlos vendo o pedido da Maria](../prints/18-ataque-idor-pedido-alheio.png)

## Força bruta no login

Variável: `VULN_NO_RATE_LIMIT=true`

O teste foi errar a senha várias vezes seguidas na mesma conta.

No modo normal, o limite é de 5 tentativas a cada 15 minutos por IP. Depois disso a
resposta é 429. O limite conta também os logins corretos.

Com a variável ligada, o limite por IP some, mas a conta ainda é bloqueada por 15
minutos depois de 5 erros. São duas proteções separadas e a variável só desliga uma.
Ainda seria possível testar uma senha comum em muitas contas diferentes.

## Quebra de hash

Variável: `VULN_SHA1_PASSWORDS=true`, seguida de `npm run db:seed` para regravar as senhas

Com ela, as senhas são salvas em SHA1 sem salt. O hash registrado na planilha de
pentest foi o `7c4a8d09ca3762af61e59520943dc26494f8941b`, que o CrackStation devolveu
como `123456`.

No modo normal as senhas usam bcrypt com custo 12. Cada hash tem um salt próprio, e
por isso as tabelas prontas do CrackStation não servem.

## Dados sensíveis no banco

Variável: `VULN_PLAINTEXT_SENSITIVE=true`

A verificação foi feita com consultas direto nas tabelas `usuarios` e `pagamentos`. Com
a variável ligada, um cadastro novo grava o CPF assim: `plain:11122233396`. No modo
normal, CPF, telefone e cartão ficam cifrados com AES-256-GCM. O CVV não é salvo em
nenhum dos dois.

Print: [tabelas no modo normal](../prints/11-op-banco-dados-cifrados.png)

## Mensagens de erro

Variáveis: `VULN_VERBOSE_ERRORS=true` e `VULN_SQL_INJECTION=true`

Uma aspa simples na busca já quebra a consulta. A página de erro mostrou a mensagem do
MariaDB, os nomes dos arquivos e os caminhos no servidor, o que ajuda a montar os
outros ataques.

No modo normal aparece só uma mensagem genérica. O detalhe fica no log do servidor.

Print: [erro do MariaDB na tela](telas/ataque-erro.png)

## Outras verificações no modo normal

| O que foi verificado | Como | Resultado |
|---|---|---|
| CSRF | envio de formulário sem o campo `_csrf` | 403 |
| Cabeçalhos HTTP | inspeção da resposta | CSP, HSTS, X-Frame-Options e X-Content-Type-Options presentes |
| Auditoria | consulta à tabela `logs_auditoria` depois de logar e comprar | login e compra registrados com IP ([print](../prints/12-op-auditoria.png)) |

O `tests/pentest.js` confere três pontos automaticamente: login válido, SQL Injection
no login e IDOR. Ele faz três logins por execução, então a segunda execução seguida
esbarra no limite de tentativas. Reinicie o servidor antes de repetir.

## O que não foi concluído

A varredura com Nessus e o mapeamento de portas com nmap estavam previstos na planilha
de testes, mas os resultados não foram registrados.
