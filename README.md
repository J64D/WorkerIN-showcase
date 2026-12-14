# WorkerIN

**Plataforma de conexões profissionais entre freelancers e empresas.**

[![Status: em produção](https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-brightgreen)](https://workerin.vercel.app)
![Front-end: Vanilla JavaScript](https://img.shields.io/badge/front--end-Vanilla%20JavaScript-f7df1e)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3fcf8e?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-tempo%20real-blue)
![PWA](https://img.shields.io/badge/PWA-instal%C3%A1vel-5a0fc8)

> **Acesse a plataforma:** [workerin.vercel.app](https://workerin.vercel.app)

O **WorkerIN** aproxima talento e oportunidade em uma experiência direta e visual. Freelancers apresentam seu trabalho em perfis ricos, empresas publicam demandas e projetos, e os dois lados se descobrem por uma interface de arrastar (swipe), demonstram interesse mútuo e conversam em tempo real — sem intermediários desnecessários e sem sair da plataforma.

Este repositório é a **vitrine pública** do produto: apresenta a interface, as funcionalidades e a arquitetura em alto nível. O código-fonte do WorkerIN é proprietário e fechado (veja o aviso ao final).

## Capturas da interface

### Boas-vindas

![Tela de boas-vindas do WorkerIN](docs/screenshots/01-boas-vindas.png)

### Descobrir — perfis em cards com arrastar (swipe)

![Tela Descobrir, com cards de perfis profissionais](docs/screenshots/02-descobrir.png)

### Ao vivo — lives e projetos

![Tela Ao vivo, com lives e projetos da comunidade](docs/screenshots/03-ao-vivo.png)

### Login e cadastro

![Tela de login e cadastro do WorkerIN](docs/screenshots/05-login.png)

## Funcionalidades

- **Descobrir com arrastar (swipe):** navegação por cards de perfis com gestos de arrastar, ações rápidas de interesse e descarte, e filtros por categoria e área de atuação.
- **Interesse e match:** quando os dois lados demonstram interesse, a conexão é formada e a conversa é liberada.
- **Mensagens em tempo real:** chat instantâneo entre freelancer e empresa após o match, com entrega imediata via WebSocket.
- **Lives:** transmissões ao vivo para apresentar trabalho, tirar dúvidas e criar presença na comunidade.
- **Projetos:** publicação e descoberta de projetos e demandas, com candidaturas e acompanhamento pela plataforma.
- **Perfis de freelancer e de empresa:** perfis completos com especialidades, portfólio, localização e informações de contratação.
- **GPS e distância:** ordenação e exibição por proximidade, para priorizar conexões relevantes na região.
- **Login flexível:** acesso com e-mail e senha, **Google** ou **GitHub** (OAuth).
- **Recuperação de senha:** fluxo de redefinição por e-mail, com links temporários e seguros.
- **PWA:** experiência instalável, rápida e adaptada a desktop e dispositivos móveis.

## Arquitetura

| Camada | Tecnologia | Papel |
| --- | --- | --- |
| Front-end | JavaScript puro (Vanilla JS), hospedado na **Vercel** | Interface leve, sem framework, com carregamento rápido e experiência de PWA |
| API | **Node.js** + **Express**, hospedada no **Render** | Regras de negócio, autenticação, match, projetos e integrações |
| Banco de dados e autenticação | **Supabase** (PostgreSQL + Auth) | Persistência relacional, identidade e sessões |
| Tempo real | **WebSocket** | Mensagens instantâneas e atualizações ao vivo |
| E-mail transacional | **Brevo** (SMTP) | Confirmações, recuperação de senha e notificações |
| Pagamentos | **Mercado Pago** | Cobranças e confirmações de pagamento da plataforma |

A separação entre front-end, API e serviços gerenciados mantém o produto simples de operar e fácil de evoluir: a interface é estática e distribuída globalmente, enquanto a lógica sensível fica concentrada na API.

## Segurança

- **CORS restrito:** a API só aceita requisições das origens oficiais da plataforma.
- **Rate limit:** limites de requisições por origem para conter abuso e automações maliciosas.
- **CSP (Content Security Policy):** política de conteúdo que reduz o risco de injeção de scripts.
- **Headers de segurança:** cabeçalhos HTTP defensivos aplicados nas respostas da aplicação.
- **Senha mínima:** exigência de força mínima no cadastro e na redefinição de senha.
- **Webhook assinado:** notificações de pagamento validadas por assinatura antes de qualquer confirmação.
- **Autenticação gerenciada:** sessões e identidade apoiadas no Supabase Auth, com provedores OAuth (Google e GitHub).

## Sobre este repositório

Este repositório existe apenas como **vitrine** do WorkerIN. Ele não contém o código-fonte da plataforma, não é um projeto open source e não traz instruções de instalação ou replicação do serviço.

---

**WorkerIN** — talento e oportunidade, em sintonia.

© Scarlet Studio. Todos os direitos reservados. O código-fonte, a marca e os ativos do WorkerIN são proprietários e fechados; este repositório é somente uma apresentação pública do produto.
