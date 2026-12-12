# Arquivamento do Supabase — Bar da Cássia (12/12/2026)

Este ramo preserva o código e a estrutura do projeto Cacia antes de sua pausa para liberar a vaga do plano gratuito. Não é um backup completo de dados.

## Estrutura preservada
- As 15 migrações em `supabase/migrations/` (001 a 015) correspondem aos nomes registrados no banco remoto.
- `schema-inventory-20261212.json` contém inventário do catálogo PostgreSQL: tabelas, colunas e tipos, nomes de constraints, índices, políticas, assinaturas de funções e triggers.
- Os fontes das três Edge Functions estão em `supabase/functions/`: account-delete, deezer-proxy, spotify-connect, além de _shared.
- `supabase/config.toml` e `supabase/email-templates/` contêm a configuração versionada e os templates.

## Inventário de dados antes da pausa
| Tabela | Registros |
|---|---:|
| catalog_codes | 12729 |
| song_interactions | 107 |
| profiles | 6 |
| staff | 2 |
| bar_settings | 1 |
| song_requests | 2 |
| site_features | 1 |
| admin_audit_logs | 13 |
| music_profiles | 0 |

Também existiam 6 usuários no Auth, 1 bucket e 4 objetos no Storage. As contagens são uma fotografia, não uma cópia dos registros.

## Recuperação
1. Antes de exclusão definitiva, obter e guardar em local privado o backup lógico e os arquivos de Storage. O repositório é público: não inserir dados pessoais, tokens, hashes de senhas, segredos, chaves ou arquivos privados.
2. O projeto pausado pode ser restaurado pelo Dashboard dentro da janela de restauração indicada pela Supabase (atualmente até um ano). A pausa interrompe as APIs e o login; não é uma estratégia de backup permanente.
3. Para reconstrução em outro projeto, seguir as migrações na ordem, restaurar dados e arquivos a partir do backup privado, reconfigurar Auth, URLs de callback, provedores, secrets e Edge Functions, atualizar as variáveis do aplicativo e testar RLS, login, catálogo e pedidos.
4. Não executar migrações sobre o banco Vitrine Inspira ou o portal institucional.

Referências: https://supabase.com/docs/guides/platform/free-project-pausing e https://supabase.com/docs/guides/platform/backups

## Limitações
O inventário não substitui um dump PostgreSQL nem confirma equivalência integral entre o SQL versionado e o banco remoto. Os dados reais, usuários, Storage, configurações hospedadas e segredos não foram exportados nesta etapa. Não excluir o projeto antes de validar uma cópia privada recuperável.
