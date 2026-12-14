# Kandidato.ai

PWA mobile-first para criação guiada de currículos, pré-visualização A4, exportação PDF e cartas de apresentação.

## Funcionalidades
- PWA instalável, optimizada para iPhone Safari, com cache offline da interface.
- Interface responsiva, modo claro/escuro e Português/Inglês.
- Criador de CV em cinco passos, foto opcional, experiências e formações múltiplas, competências e idiomas.
- Três modelos de currículo e exportação PDF através da impressão A4.
- Carta de apresentação gerada por IA.
- Conta Supabase, sincronização de documentos e saldo de créditos.
- Pacotes de créditos: 1.000 Kz (1), 1.800 Kz (2) e 2.500 Kz (3).
- Painel administrativo para revisão de comprovativos e gestão manual de créditos.

## Backend Supabase
O Kandidato.ai usa o projecto Supabase existente **Sebenta-ai** (ref: `gsudzeqzddctwmpkpcgn`), sem alterar as tabelas existentes da Sebenta.ai. Os dados do Kandidato.ai ficam isolados nas tabelas:
- `public.ka_profiles` — perfil e saldo de créditos.
- `public.ka_documents` — CV, carta e janela de edição de 24 horas.
- `public.ka_payments` — pacotes e comprovativos.

As três tabelas têm RLS activa. Os comprovativos são guardados no bucket privado `ka-payment-proofs`. A Edge Function `kandidato-ai` valida a sessão, encaminha pedidos para a Gemini usando o segredo de servidor `GEMINI_API_KEY`, analisa comprovativos e aplica as operações de créditos. A chave Gemini não é enviada para o navegador.

## Pagamentos e validação
O utilizador pode pagar por Multicaixa Express ou transferência bancária e anexar o comprovativo. A IA extrai valor, data, destinatário e referência para ajudar a análise. **A extração por IA não confirma liquidação bancária**: cada comprovativo fica pendente até aprovação no Painel Admin. Os créditos só são adicionados após essa aprovação. Esta regra evita creditar capturas de ecrã falsificadas ou transferências não concluídas.

O administrador configurado na função é `quiryrich@gmail.com`. A função de aprovação é idempotente e não permite aprovar duas vezes o mesmo comprovativo.

Um crédito desbloqueia um documento de candidatura: um CV e a respectiva carta, com edições nesse documento durante 24 horas. O download do CV e da carta usa o mesmo crédito.

## Autenticação
A aplicação usa Supabase Auth com e-mail e palavra-passe. Para que o registo entre imediatamente sem confirmação por e-mail, desactivar **Confirm email** em Supabase Dashboard → Authentication → Sign In / Providers → Email. Esta definição do projecto ainda precisa de ser confirmada no Dashboard; a aplicação detecta quando o Supabase exige confirmação.

## Segurança
- A chave publishable Supabase no frontend é pública por desenho; RLS protege os registos.
- Nunca colocar chaves secretas ou service-role no repositório.
- Créditos e campos de pagamento são alterados apenas pelas funções SQL protegidas.
- A validação de comprovativos não substitui a confirmação da entrada do dinheiro na conta.

## Publicação
GitHub Actions valida a sintaxe JavaScript e publica a branch `main` no GitHub Pages.
URL: https://luciobendinhaadao.github.io/Kandidato.ai/
