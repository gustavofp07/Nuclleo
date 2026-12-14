# Nuclleo

[Documentação do projeto](https://docs.google.com/document/d/1p9X3yVl2zrielUDfeyDQt40x4T5ccRGgrFa-IdGcJw8/edit?usp=sharing)

Link do vídeo de demonstração do projeto: [LINK_DO_VIDEO](https://youtu.be/PgJHhTR2QDE)

## Sobre

O **Nuclleo** é um marketplace comunitário para quem compra e vende produtos usados dentro da própria região. Os usuários entram em comunidades, publicam anúncios de venda ou de procura ("compra"), conversam com os interessados, fecham a negociação e avaliam um ao outro. O projeto nasceu como alternativa aos grupos de "catira" do WhatsApp, onde os anúncios se perdem no meio das conversas e o número de telefone e dados pessoais de todos os integrantes ficam expostos.

### Problema que resolve

- **Anúncios perdidos e mal organizados** nos grupos de WhatsApp, que obrigam a reenviar a mesma postagem várias vezes
- **Exposição de dados pessoais** (telefone e perfil) a todos os integrantes de um grupo, o que abre brecha para golpes

### Diferenciais

- **Catálogo fixo por comunidade**, com busca por título ou descrição e filtro por venda ou compra
- **Anúncio de compra:** o usuário publica um anúncio de compra e quem tem o produto entra em contato
- **Privacidade:** a negociação acontece no chat interno, sem trocar telefone, e CPF, CEP e e-mail não aparecem para outros usuários
- **Comunidades próximas** pelo CEP, para negociar pessoalmente na região
- **Reputação:** avaliação de 1 a 5 ao fim de cada negociação, com a média visível no perfil
- **Moderação:** denúncias analisadas por administradores, com suspensão temporária, banimento e histórico de sanções

## Tecnologias

### Frontend

| Tecnologia | Descrição |
|------------|-----------|
| [Angular](https://angular.dev/) | Framework principal (versão 20) |
| [Ionic Framework](https://ionicframework.com/) | UI Framework (versão 8) |
| [Capacitor](https://capacitorjs.com/) | Build do app Android (versão 8) |
| TypeScript | Linguagem |
| STOMP / SockJS | Chat e notificações em tempo real |
| [Netlify](https://www.netlify.com/) | Hospedagem do front web |

### Backend

| Tecnologia | Descrição |
|------------|-----------|
| [Java](https://www.oracle.com/java/) | Linguagem (versão 21) |
| [Spring Boot](https://spring.io/projects/spring-boot) | Framework para API REST e WebSocket (versão 3.5) |
| Spring Security + JWT | Autenticação e perfis `USUARIO` e `ADMINISTRADOR` |
| Spring Data JPA | Persistência |
| [PostgreSQL (Neon)](https://neon.com) | Banco de dados |
| [Render](https://render.com) | Hospedagem da API (via `Dockerfile`) |
| Swagger (springdoc) | Documentação da API |

### APIs externas

- **[ViaCEP](https://viacep.com.br/):** valida o CEP e retorna cidade e UF
- **Gerenciador de Arquivos:** serviço separado que recebe as imagens, armazena no Cloudinary e devolve a URL pública (`ARQUIVOS_API_URL`)

### DevOps & Ferramentas

- **Controle de Versão**: Git
- **Gerenciador de Pacotes**: npm (front) e Maven (back)
- **Contêiner**: Docker

---

## Arquitetura

```
Nuclleo
├── .vscode
├── documentacao
├── nuclleo
│   ├── .vscode
│   ├── .env.example
│   ├── nuclleo (Backend)
│   │   └── src
│   │       └── ...
│   └── nuclleoFront (Frontend)
│       └── src
│           └── ...
├── .gitignore
├── index.html
├── netlify.toml
└── README.md
```

## Rodando o back-end

1. Copie `nuclleo/.env.example` para `nuclleo/.env` e preencha as variáveis. O `.env` não vai para o git.
2. Rode a classe `NuclleoApplication` pelo VS Code: a configuração em `nuclleo/.vscode/launch.json` já carrega o `.env`.
   Pelo terminal (com as variáveis exportadas):
   ```bash
   cd nuclleo/nuclleo && ./mvnw spring-boot:run
   ```
3. A documentação da API fica em `http://localhost:8080/swagger-ui.html`.

## Rodando o front-end

```bash
cd nuclleo/nuclleoFront
npm install
npm start
```

Abre em `http://localhost:4200` (ou `ionic serve`, em `:8100`). A URL da API fica em `src/environments/environment.ts`. Hoje ela aponta para o servidor de produção; para usar o back-end local, troque para `http://localhost:8080`.

Para gerar o app Android: `npm run build && npx cap sync android` e abra a pasta `android` no Android Studio.

## Dados de teste

O arquivo `nuclleo/nuclleo/src/main/resources/import.sql` cria usuários de teste (senha `123456` para todos):

- usuários comuns: `gustavo@gmail.com`, `ana@gmail.com`, `pedro@gmail.com`, `julia@gmail.com`
- administradores: `gt@gmail.com`, `manel@gmail.com`

> ⚠️ O script começa com `TRUNCATE` em todas as tabelas, então **apaga todos os dados**. Use só em banco de desenvolvimento, nunca no de produção.

## Segurança e privacidade

- Autenticação por JWT. Perfis `USUARIO` e `ADMINISTRADOR` (`SecurityConfig`).

## Autores

- **Emanuel Caetano Rangel** - [@e-rangel](https://github.com/e-rangel)
- **Gustavo Ferreira Pedrosa** - [@gustavofp07](https://github.com/gustavofp07)

---