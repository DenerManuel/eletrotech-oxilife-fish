# Eletrotech / Oxilife Fish

Site institucional dinâmico da **Eletrotech Sistemas Elétricos** e catálogo da tecnologia **Oxilife Fish**, desenvolvido para apresentar a empresa, seus serviços, produtos e canais de contato.

## Sobre a Eletrotech

Com atuação em Marechal Cândido Rondon — Paraná, a Eletrotech reúne engenharia elétrica, automação industrial e soluções voltadas à piscicultura e ao agronegócio aquícola.

Desde 2018, a empresa atua com:

- Soluções elétricas e projetos industriais
- Manutenção de motores e bombas d'água
- Automação de viveiros e aeradores
- Instalações rurais, comerciais e industriais
- Atendimento técnico emergencial

## Oxilife Fish

A **Oxilife Fish** é uma tecnologia patenteada para monitoramento contínuo de tanques de piscicultura.

A sonda oferece:

- Monitoramento de oxigênio dissolvido
- Monitoramento de temperatura
- Alertas sonoros e remotos
- Acionamento inteligente de aeradores
- Segurança contínua para viveiros escavados

## Conteúdo do site

- **Início** (`index.html`) — apresentação da Eletrotech e da tecnologia Oxilife Fish
- **Quem Somos** (`quem-somos.html`) — trajetória, fundadores e atuação da empresa
- **Oxilife Fish** (`oxilife-fish.html`) — especificações da sonda, simulação da interface IoT e depoimentos
- **Catálogo** (`catalogo.html`) — equipamentos, busca, filtros por categoria e galeria de fotos
- **Serviços** (`servicos.html`) — automação, manutenção, instalações e atendimento emergencial
- **FAQ** (`faq.html`) — respostas às dúvidas mais frequentes
- **Contato** (`contato.html`) — formulário integrado ao WhatsApp e localização da matriz

## Arquitetura e Estrutura do Projeto

- **Front-end:** `HTML5`, `CSS3` (`css/styles.css`) e `JavaScript` puro (`js/main.js`), com conteúdo estático de reserva caso a API esteja indisponível.
- **Gestão de Conteúdo (CMS):** Integração em tempo real com **Sanity CMS** via `js/sanity.js` e definição de schemas em `studio/schemaTypes/` (produtos, categorias, serviços, FAQ e depoimentos).
- **Multilíngue:** Suporte a Português (`PT`), Espanhol (`ES`) e Inglês (`EN`) via `js/traducoes.js` e campos traduzidos no Sanity.

## Atendimento

Matriz em Marechal Cândido Rondon — PR.

- WhatsApp: (45) 9924-1306
- E-mail: contato@eletrotech.com.br
