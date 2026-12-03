# História Cabeluda

Enigmas mórbidos (estilo "histórias sombrias") para jogar presencialmente. Um celular só: o narrador sorteia, lê o enigma, segura o botão para ver a solução. +18.

## Rodar

```bash
npm install
npm run dev      # http://localhost:5173 (abre no celular pelo IP da rede)
npm run check    # valida src/data/historias.json
npm run build
```

## Dados

`src/data/historias.json`: `id`, `titulo`, `enigma`, `solucao`, `tags` (pesada, picante, absurda, vergonhosa), `dificuldade` (1 a 3).
Histórias já jogadas e filtros ficam no localStorage do aparelho.

## Deploy (Vercel)

Importe o repositório na Vercel. Nada para configurar: `vercel.json` já define build e cache. Sem servidor.
