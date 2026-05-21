# AG Mallorca — Diagnóstico de Linguagem Visual

Questionário web standalone para Gizelle responder.

---

## ESTRUTURA

```
deploy_ag_mallorca/
├── index.html         ← arquivo principal
└── images/            ← 30 imagens (15 pares × 2 lados)
    ├── Par01_Sala_LadoA.jpg
    ├── Par01_Sala_LadoB.jpg
    ├── Par02_Cozinha_LadoA.jpg
    ├── ...
    └── Par15_Fachada_LadoB.jpg
```

---

## DEPLOY NO VERCEL (recomendado, mais fácil)

### Opção 1 — Via interface web (sem terminal)

1. Acesse https://vercel.com e crie uma conta grátis (login com Google)
2. Clique em "Add New..." → "Project"
3. Clique em "Browse" no campo "Import Git Repository" e mude para "Upload directly"  
   (ou arraste a pasta `deploy_ag_mallorca` para o navegador)
4. Em "Configure Project":
   - **Project Name:** `ag-mallorca-diagnostico` (vai virar parte da URL)
   - **Framework Preset:** `Other`
   - **Root Directory:** deixe vazio
5. Clique em "Deploy"
6. Aguarde ~30 segundos
7. Pronto. Você recebe uma URL tipo `https://ag-mallorca-diagnostico.vercel.app`

### Opção 2 — Via CLI (se preferir terminal)

```bash
npm i -g vercel
cd deploy_ag_mallorca
vercel
# Seguir prompts. Confirmar tudo com Enter.
```

---

## DEPLOY NO NETLIFY (alternativa)

1. Acesse https://app.netlify.com/drop
2. Arraste a pasta `deploy_ag_mallorca` inteira para a página
3. Pronto. Recebe URL automática.

---

## DOMÍNIO CUSTOMIZADO (opcional)

Se quiser uma URL bonita tipo `diagnostico.agmallorca.com.br`:

1. No Vercel/Netlify, vá em "Settings" → "Domains"
2. Adicione o domínio desejado
3. Configure o registro DNS conforme instruções da plataforma

---

## FLUXO PARA A GIZELLE

1. Você manda o link gerado (ex: `ag-mallorca-diagnostico.vercel.app`)
2. Ela abre no celular ou notebook
3. Responde Sessão 1 (~45 min)
4. As respostas são salvas automaticamente no navegador dela
5. Ela pode fechar a aba e voltar depois — vai cair na mesma posição
6. Faz Sessão 2 (~45 min)
7. Na tela final, clica em **"Baixar respostas"**
8. Recebe um arquivo `.json` no celular/computador
9. Manda esse arquivo pra você (WhatsApp/email)

**Atenção:** se ela trocar de aparelho ou limpar o cache do navegador, as respostas salvas são perdidas. Recomende fortemente que ela use o MESMO aparelho do início ao fim, e baixe o arquivo logo após concluir.

---

## MENSAGEM SUGERIDA PARA A GIZELLE

> Gi, preparei um questionário pra gente definir juntos a linguagem visual da AG Mallorca dos próximos anos. São 7 blocos divididos em 2 sessões de ~45min cada.
>
> Link: [colar URL do Vercel aqui]
>
> Importante:
> - Use o mesmo aparelho do começo ao fim (as respostas ficam salvas no navegador)
> - Pode fechar e voltar quando quiser — não perde nada
> - Na última tela, baixe o arquivo .json e me manda
> - Não tem resposta certa. Quero saber o que VOCÊ sente.
>
> Faça num momento de calma. Idealmente: dorme com a Sessão 1 antes de fazer a Sessão 2.

---

## QUANDO ELA TE MANDAR O ARQUIVO .JSON

Me envie o arquivo aqui no chat. Eu vou:

1. Analisar padrão de escolhas do Bloco 2 (Lado A vs Lado B)
2. Mapear as palavras escolhidas no Bloco 3 contra o posicionamento construído
3. Consolidar a Biblioteca de Materiais (Bloco 6) → entra no Playbook
4. Identificar conflitos entre o que ela diz e o que ela escolhe
5. Refinar os tópicos 1-4 do posicionamento com base nas respostas
6. Partir para a Fase 2 (Operação Interna)

---

## TROUBLESHOOTING

**As imagens não carregam:**
- Confirme que a pasta `images/` está dentro da pasta de deploy
- Confirme que os nomes dos arquivos estão exatamente como o código espera (case-sensitive)
- Tente refazer o deploy

**O questionário não salva as respostas:**
- O navegador da Gizelle pode estar em modo anônimo/incógnito → peça pra usar modo normal
- O localStorage pode estar desabilitado nas configurações dela
- Em último caso, ela pode baixar parcialmente (botão "Salvar progresso" na pausa)

**Quer fazer alterações no questionário:**
- Edite `index.html` no editor de texto
- Faça novo deploy (Vercel detecta automaticamente se conectado a Git, ou re-upload manual)
- As respostas já salvas pela Gizelle NÃO são perdidas — ficam no navegador dela

---

## ARQUIVOS RELACIONADOS

- `questionario_ag_mallorca.docx` — referência textual completa do questionário
- `AG_Mallorca_15_pares_compostos.zip` — versão composta das imagens (não usadas aqui, mas guardar como backup)
