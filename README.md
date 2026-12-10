# Kandidato.ai

PWA mobile-first para criação guiada de currículos, pré-visualização A4, exportação PDF e cartas de apresentação.

## Funcionalidades
- PWA instalável com ícones PNG 180×180 e 512×512.
- Interface responsiva, iPhone Safari, modo claro/escuro e Português/Inglês.
- Criador de CV em cinco passos, foto opcional, múltiplas experiências e formações, competências e idiomas.
- Três modelos de currículo e exportação PDF sem marca d'água através da impressão A4.
- Carta de apresentação gerada por IA e exportável em PDF.
- Dados guardados localmente no dispositivo e cache offline da interface.

## Publicação
O workflow em `.github/workflows/deploy.yml` publica automaticamente a branch `main` no GitHub Pages.
URL: https://luciobendinhaadao.github.io/Kandidato.ai/

## IA e segurança
O protótipo usa uma chave Gemini inserida pelo próprio utilizador e guardada em localStorage. Isto é apenas para testes individuais: a chave fica acessível no navegador. Antes de abrir ao público, mover as chamadas para um backend seguro com autenticação, limites de uso e proteção contra abuso. Nunca guardar segredos no repositório.

## Dados e VIP
Os dados do CV ficam no dispositivo. A área VIP é apenas uma preparação visual; não há pagamentos, subscrições nem autenticação VIP ativos.
