# App de Acompanhamento — Saúde da Jéssica

Página web única (`index.html`), espelhada do app do Ítalo, com o treino atual dela (Treino A/B/C/D na academia), cardápio base e metas, e um painel de evolução. Dados salvos separadamente dos do Ítalo (chave própria no navegador) — pode ser instalado no mesmo celular sem misturar os registros.

## Como usar no celular

**Opção mais simples — abrir o arquivo direto:**
1. Envie o arquivo `index.html` pra ela mesma (WhatsApp, e-mail, AirDrop) e abra no navegador do celular
2. No menu do navegador, use "Adicionar à tela inicial" pra ele ficar com cara de app
3. Os dados ficam salvos no navegador (localStorage) — funciona offline depois de aberto uma vez

**Opção recomendada (mais robusta) — hospedar gratuitamente:**
Dá pra publicar essa página no **GitHub Pages** (gratuito), com link fixo e "instalável" como PWA — mesmo passo opcional já oferecido pro app do Ítalo.

## Como funciona

- **Hoje**: registre água (botões rápidos), peso do dia, o treino feito (Treino A/B/C/D ou Descanso) com cargas/reps por série, troca de exercício quando algo está ocupado, refeições do dia (escolha do cardápio) e observações
- **Treino**: referência dos 4 treinos (A/B/C/D) e grade da semana. Todos incluem um bloco de "core seguro" (ativação de transverso, prancha modificada, bird-dog, ponte de glúteo, pallof press) no lugar de abdominal tradicional, por causa da diástase
- **Dieta**: referência do cardápio base (~2.600kcal, ~115g proteína, 2,8-3L água) e facilitadores de praticidade
- **Painel**: evolução do peso, água, progressão de carga por exercício, histórico de treinos, frequência (últimos 14 dias) e badges/streaks

Não tem aba de Cardio/corrida nem Treino Casa — ela treina só na academia, sem plano de corrida por enquanto.

## Backup e revisão com o Claude

Na aba **Painel → Dados**, use "Exportar JSON" de tempos em tempos. Pode ser salvo aqui na pasta (`Treino e dieta/Jéssica/App/backups/`) pra eu revisar a evolução e ajustar o treino/dieta.

## Atualizando o plano

Conforme o `jessica-treino-coach` e o `jessica-nutri-dieta` ajustarem o treino/cardápio nos arquivos markdown (`Treino e dieta/Jéssica/Treinos/` e `Treino e dieta/Jéssica/Dieta/`), o objeto `PLAN` no início do `<script>` do `index.html` deve ser atualizado junto, pra manter o app sincronizado com o plano oficial.
