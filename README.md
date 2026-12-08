# Kandidato.ai

Copiloto de emprego e carreira para jovens, otimizado para telemóvel.

## Funcionalidades
- Painel inicial e progresso do perfil profissional
- Criador de CV guiado por cinco etapas, pré-visualização e impressão em PDF
- Carta de apresentação e palavras-chave adaptadas à vaga
- Simulador de entrevista com perguntas e dicas geradas por IA
- Perfil, alternador PT/EN, modo claro/escuro e área VIP preparada
- PWA instalável e cache offline da interface

## Publicação
O workflow em `.github/workflows/deploy.yml` publica automaticamente no GitHub Pages em cada push para `main`. Em Settings → Pages, se solicitado, selecionar GitHub Actions como origem.

URL prevista: https://luciobendinhaadao.github.io/Kandidato.ai/

## IA e segurança
A integração atual aceita uma chave Gemini inserida pelo utilizador e guarda-a no armazenamento local do dispositivo. É um modo de protótipo, não adequado a uma aplicação pública multiutilizador. Antes de lançar a todos, mover chamadas Gemini para um backend seguro e implementar autenticação, limites de utilização e proteção de dados. Nunca colocar uma chave secreta no repositório.

## PDF
A exportação usa a função de impressão do navegador; escolher “Guardar como PDF”. O CV tem uma folha de impressão dedicada. A carta também pode ser impressa separadamente.

## Dados
Os dados de CV e perfil ficam no dispositivo do utilizador. O VIP é apenas uma área preparada visualmente; não há cobrança nem autenticação VIP ativa.
