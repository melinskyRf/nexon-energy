# Nexon Energy Group

Site institucional de energia com mapa interativo, indicadores, notícias e carreiras.

## Como explorar

Explore os segmentos de energia e use o mapa para comparar regiões. Em seguida, consulte os indicadores e as oportunidades de carreira.

## Desenvolvimento local

O projeto usa React, TypeScript e Vite. Use Node.js 22.13+ e npm. Na raiz do repositório, execute

```sh
npm ci --legacy-peer-deps
```

Inicie com `npm run dev` e abra o endereço indicado pelo terminal.

## Onde alterar

- [Estrutura da aplicação](src/App.tsx)
- [`src/components/InteractiveMap.tsx`](src/components/InteractiveMap.tsx)
- [Dependências e comandos](package.json)

Atualize o mapa em conjunto com GlobalNumbers e Dashboard para manter regiões e totais coerentes.

## Validação e publicação

Use `npm test` para rodar a suíte local. Use `npm run lint` para verificar o código. Gere a versão de produção com `npm run build`. Publique o conteúdo de `dist/`. Configure o servidor para devolver `index.html` ao abrir uma rota do aplicativo diretamente.
