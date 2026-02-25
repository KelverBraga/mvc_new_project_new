
#

Aplicação web Ruby on Rails (estrutura padrão). Este README reúne instruções rápidas para instalar, executar e testar o projeto em ambiente de desenvolvimento.

## Resumo

- **Stack:** Ruby on Rails
- **Ruby:** 3.2.x (ver `vendor/bundle/ruby/3.2.0`)
- **Banco (desenv):** SQLite3 (arquivos em `storage/`)

## Pré-requisitos

- Ruby 3.2.x
- Bundler
- SQLite3 (ou ajuste `config/database.yml` para outro SGBD)
- Node.js + npm/Yarn (apenas se estiver usando assets que precisem de compilation)

## Instalação (desenvolvimento)

1. Clone o repositório e entre na pasta do projeto.

```bash
cd teste_app
```

2. Instale as gems:

```bash
bundle install
```

3. Crie e prepare o banco de dados (migrations + seeds):

```bash
bin/rails db:setup
```

4. Inicie o servidor em ambiente de desenvolvimento:

```bash
bin/rails server
# ou, se existir e estiver configurado, usar `bin/dev`
```

Abra http://localhost:3000

## Testes

- Execução da suíte de testes unit/integration:

```bash
bin/rails test
```

## Segurança e análise estática

- Rodar scanner de segurança (quando configurado):

```bash
bundle exec brakeman
bundle exec bundler-audit check --update
```

## Banco de dados

- Configuração principal: `config/database.yml`.
- Em desenvolvimento o projeto usa SQLite (`storage/development.sqlite3`). Para produção, configure variáveis de ambiente e um SGBD adequado.

## Deploy

- Este projeto usa Puma por padrão (veja `config/puma.rb`).
- Há suporte a contêineres (existe `docker-entrypoint*`), ajuste o `Dockerfile`/compose conforme necessário.

## Estrutura do projeto (resumo)

- `app/` — controladores, modelos, views, assets
- `config/` — configurações da aplicação e do servidor
- `db/` — migrations e schema
- `test/` — testes automatizados
- `bin/` — scripts executáveis (rails, setup, dev, etc.)

## Contribuição

- Abra uma issue para discutir mudanças significativas.
- Envie PRs com descrições claras e testes quando aplicável.

## Licença

- Nenhuma licença foi especificada neste repositório. Para adicionar, crie um arquivo `LICENSE` na raiz.

---

Arquivo criado automaticamente: README básico para orientar desenvolvedores a iniciar e entender rapidamente o projeto.
