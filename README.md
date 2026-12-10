# Operação Cliques — BBZ

Aplicação da gincana interna da BBZ.

## Estado atual

- `index.html`: prévia visual responsiva baseada na referência aprovada.
- Ainda não há autenticação de participantes, submissão de fotos, ranking compartilhado, painel administrativo ou integração OneDrive.
- Não inserir segredos, dados pessoais ou fotos neste repositório público.

## Publicação gratuita com GitHub Pages

1. Abra **Settings → Pages**.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. O workflow em `.github/workflows/pages.yml` publicará o conteúdo após cada push na branch `main`.

## Próximas etapas técnicas

1. Conectar um backend (Supabase) para dados, autenticação administrativa e armazenamento privado de imagens.
2. Criar políticas de acesso (RLS) e validação de uploads.
3. Implementar submissões e aprovação de missões, pontuação e ranking compartilhado.
4. Configurar integração Microsoft Graph/OneDrive usando credenciais somente no servidor, se a autorização disponível permitir.
5. Testar em dois celulares antes de divulgar o endereço oficial.

A prévia visual não deve ser usada como sistema oficial até essas etapas estarem concluídas.
