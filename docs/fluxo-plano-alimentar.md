# Especificação do fluxo — Plano Alimentar (14 etapas)

Fluxo guiado do simulador fiel da ferramenta de plano alimentar do ClinicLabs, conforme a proposta do Gemini. As etapas abaixo são as do próprio arquivo (`SIM_STEPS` no `index.html`), na ordem em que o botão **Simular Fluxo** as percorre. Cada etapa move o cursor animado até o elemento, destaca com pulso e executa a ação.

| # | Etapa | O que acontece |
|---|-------|----------------|
| 1 | Enviar por e-mail | Abre o envio do plano por e-mail e volta ao editor |
| 2 | Carregar modelo | Abre a seleção de modelo de plano e fecha |
| 3 | Exportar & Dias da semana | Abre a edição dos dias da semana do plano e salva |
| 4 | Ver todos os nutrientes | Abre a tela completa de nutrientes e volta ao editor |
| 5 | Adicionar nova refeição | Cria uma nova refeição no plano (Foto 1) |
| 6 | Adicionar alimento (Modo Lista) | Abre a busca de alimentos no modo Lista (Foto 2) |
| 7 | Buscar por Nutrientes | Troca a busca para o modo Nutrientes (Foto 5) |
| 8 | Buscar por Equivalentes | Troca a busca para o modo Equivalentes (Foto 6) |
| 9 | Voltar para Lista & Nova Medida Caseira | Volta ao modo Lista, cria uma nova medida caseira e salva (Foto 4) |
| 10 | Adicionar alimento não encontrado | Abre o cadastro de alimento não encontrado (Foto 3) |
| 11 | Salvar alimento personalizado e voltar | Salva o alimento personalizado |
| 12 | Salvar alimento na refeição e ordenar por horário | Salva o alimento na refeição e fecha o editor, ordenando por horário |
| 13 | Gerar lista de compras (30 dias) | Gera a lista de compras do plano para 30 dias e fecha |
| 14 | Fluxo completo concluído | Mensagem de conclusão das 6 telas e 14 etapas |

## Telas envolvidas

- **Editar Plano Alimentar** — tela principal, com refeições, macros e gráfico de nutrientes
- **Adicionar alimento** — nos modos Lista, Nutrientes e Equivalentes
- **Nova medida caseira**
- **Alimento não encontrado / alimento personalizado**
- **Todos os nutrientes**
- **Lista de compras (30 dias)**

## Controles do simulador

- **Simular Fluxo** — reproduz as 14 etapas automaticamente (3 segundos por etapa)
- **Anterior / Próximo** — navega etapa a etapa manualmente
- **Reset** — volta ao estado inicial
- **Painel Dev** — especificação, estado e log da etapa atual
