# Marketplace IFSP

Trabalho da disciplina de Segurança de Sistemas, do IFSP Caraguatatuba.

A proposta era construir um marketplace usando só IA e depois testar manualmente
as vulnerabilidades dele. O sistema tem cadastro, catálogo, carrinho, compra com
entrega, avaliações, área do vendedor e painel administrativo. Os nomes, CPFs,
endereços e cartões são todos fictícios.

![Página inicial da loja](docs/telas/catalogo.png)

## Testes

O sistema roda de dois jeitos. No modo normal, as proteções estão ativas. No modo
vulnerável, cada falha é ligada por uma variável `VULN_*` no `.env`. Cada ataque
foi feito nos dois modos, para comparar o resultado.

| Teste | Modo vulnerável | Modo normal |
|---|---|---|
| SQL Injection no login | entra como administrador sem senha | 401 |
| SQL Injection na busca | lista e-mails e hashes dos usuários | nenhum resultado |
| XSS nas avaliações | HTML injetado aparece na página, mas o script é barrado pela CSP | aparece como texto |
| Pedido de outro cliente (IDOR) | mostra endereço e final do cartão | 403 |
| Força bruta no login | sem limite por IP, mas a conta ainda bloqueia depois de 5 erros | 429 |
| Quebra de hash | SHA1 de `123456` quebrado no CrackStation | bcrypt |
| CPF e cartão no banco | texto puro | cifrados com AES-256-GCM |
| Mensagens de erro | mostra o erro do SQL e os caminhos do servidor | mensagem genérica |

Entrando como administrador com `' OR '1'='1' -- ` no campo de e-mail:

![Conta do administrador aberta depois do SQL Injection](docs/telas/ataque-sqli-login.png)

Busca com `UNION SELECT`, que traz os e-mails dos usuários no meio dos produtos:

![E-mails dos usuários listados no catálogo](docs/telas/ataque-sqli-busca.png)

Carlos, um cliente comum, vendo o pedido da Maria:

![Pedido da Maria aberto na conta do Carlos](docs/telas/ataque-idor.png)

HTML injetado em uma avaliação:

![Avaliação com HTML injetado](docs/telas/ataque-xss.png)

O passo a passo de cada teste, com payloads, prints e o que ficou sem fazer, está
em [docs/TESTES.md](docs/TESTES.md).

## Telas

| Produto | Compra |
|---|---|
| ![Página de produto](docs/telas/produto.png) | ![Finalização da compra](docs/telas/checkout.png) |

Painel do administrador, com os usuários e os registros de auditoria:

![Painel do administrador](docs/telas/admin.png)

## Como rodar

Precisa de Node.js e MySQL ou MariaDB.

```bash
npm install
cp .env.example .env
npm run gen:key
sudo mysql < deploy/setup-db.sql
```

Copie para o `.env` as duas chaves que o `gen:key` mostrar e troque `NODE_ENV`
para `development`. Sem isso o login não funciona em `http://localhost`. Depois:

```bash
npm run db:reset
npm start
```

A loja abre em http://localhost:3000. O `db:reset` apaga o banco e recria os dados
de exemplo.

Para testar, entre com esta conta, que também aparece na tela de login:

- E-mail: `teste@marketplace.local`
- Senha: `Teste@2026`

Ela tem acesso de administrador. Se o seu banco foi criado antes de ela existir, rode
`node scripts/criar-admin.js` para adicioná-la sem apagar os outros dados.

![Tela de login com a conta de teste](docs/telas/login.png)

Há também uma conta para cada tipo de usuário:

| E-mail | Senha | Tipo |
|---|---|---|
| maria@email.com | `Cliente@123` | cliente |
| carlos@email.com | `Cliente@456` | cliente |
| vendedor@loja.com | `Vendedor@1` | vendedor |
| admin@marketplace.local | `Admin@2026` | administrador |

A tela de login também tem um botão que entra como administrador sem senha. Ele foi
criado para a apresentação em aula e funciona nos dois modos, então não coloque este
sistema na internet.

Para instalar em uma VM com nginx e HTTPS, veja [docs/INSTALACAO_VM.md](docs/INSTALACAO_VM.md).
Para Windows, [docs/RODAR_WINDOWS.md](docs/RODAR_WINDOWS.md).

## Tecnologias

Node.js, Express, EJS e MySQL/MariaDB. Na VM, nginx e systemd.

## Outros documentos

- [docs/PENTEST.md](docs/PENTEST.md): guia usado para reproduzir os ataques
- [docs/SEGURANCA.md](docs/SEGURANCA.md): onde está cada proteção no código
- [entrega/](entrega): planilhas e evidências entregues na disciplina
