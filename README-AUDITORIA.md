# Nosso Viver em Deus — cópia independente (base de auditoria)

Esta pasta foi criada a partir do ZIP enviado, sem alterar o projeto original.

## Arquivos copiados
- `Pages/NossoViverEmDeus.html`
- `assets/CSS/global.css`
- `assets/CSS/NossoViver.css`
- `assets/JS/NossoViver.js`
- `assets/images/*`

## Dependências identificadas
- `assets/JS/Global.js`: autenticação antiga e helper HTTP; será substituído por Supabase Auth.
- `supabase/functions/couple-access/index.ts`: backend antigo; não será reutilizado.
- YouVersion API: Bíblia, índice e passagens.
- RSS do podcast: `https://anchor.fm/s/3410005c/podcast/rss`.
- Spotify: `https://open.spotify.com/show/0SIvDrNg2i4PK3937GvQEP`.
- CrossReferences: `https://www.crossreferences.org/`.

## Bloqueios antes da migração de backend
O ZIP não contém o schema SQL, as políticas RLS, as credenciais do novo projeto Supabase nem a chave/identificador do novo app YouVersion. Sem esses itens, não é seguro implementar a autenticação e migrar os CRUDs: os nomes de colunas, chaves e relações precisam ser confirmados no projeto de destino.

O HTML referencia `../assets/images/spotify-cover.png`, mas esse arquivo não existe no ZIP. O JS e o CSS ainda não foram alterados nesta etapa.
