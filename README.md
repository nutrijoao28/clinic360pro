# ClinicLabs — Ferramenta de Plano Alimentar

Nova ferramenta de plano alimentar do ClinicLabs, montada a partir da proposta do Gemini: um simulador fiel do fluxo completo de edição de plano alimentar, com as 6 telas de alimentos em 14 etapas guiadas.

## O que é

Página única (`index.html`) que reproduz a tela **Editar Plano Alimentar** do ClinicLabs:

- Refeições do plano com alimentos, quantidades e horários
- Macros e gráfico de nutrientes do plano
- Adicionar refeição e adicionar alimento (modos Lista, Nutrientes e Equivalentes)
- Nova medida caseira e alimento não encontrado (alimento personalizado)
- Carregar modelo, dias da semana, ver todos os nutrientes
- Enviar por e-mail, exportar em PDF e gerar lista de compras (30 dias)

A barra do simulador (Anterior, Simular Fluxo, Próximo, Reset, Painel Dev) percorre o fluxo completo em 14 etapas, com cursor animado e destaque do elemento de cada etapa. O Painel Dev mostra a especificação, o estado e o log de cada passo.

## Fluxo em 14 etapas

1. Enviar por e-mail
2. Carregar modelo
3. Exportar & Dias da semana
4. Ver todos os nutrientes
5. Adicionar nova refeição
6. Adicionar alimento (Modo Lista)
7. Buscar por Nutrientes
8. Buscar por Equivalentes
9. Voltar para Lista & Nova Medida Caseira
10. Adicionar alimento não encontrado
11. Salvar alimento personalizado e voltar
12. Salvar alimento na refeição e ordenar por horário
13. Gerar lista de compras (30 dias)
14. Fluxo completo concluído

Detalhes de cada etapa em [docs/fluxo-plano-alimentar.md](docs/fluxo-plano-alimentar.md).

## Como rodar localmente

Não precisa instalar nada: abra o `index.html` no navegador, ou sirva a pasta:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

É necessário acesso à internet na primeira abertura, porque as bibliotecas são carregadas via CDN.

## Tecnologias

- HTML + JavaScript puro (arquivo único)
- [Tailwind CSS](https://tailwindcss.com) 3.4.17 via CDN
- [Chart.js](https://www.chartjs.org) 4.4.1 via CDN (gráfico de nutrientes)
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 via CDN (exportação em PDF)
- Fonte Inter (Google Fonts)

## Branch

Este repositório nasce na branch `homolog`, para validação da ferramenta antes de qualquer integração ao sistema principal.
