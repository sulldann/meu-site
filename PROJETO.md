# PROJETO - Site Multi-Colecionismo (Catálogo)

## O que é
Site de catálogo multi-colecionismo. Primeiro só catalogar e marcar o que tem / falta.
Depois virar venda própria. Depois virar venda consignada.

## Coleções (não usar a palavra "nicho" no site)
### TCGs
- Pokémon (INÍCIO - primeira coleção a carregar)
- Magic
- Lorcana

### Numismática
- Moedas Nacionais
- Moedas Estrangeiras
- Cédulas Nacionais
- Cédulas Estrangeiras

## Layout
- Esquerda: menu fixo com Coleções, com sub-abas expansíveis (TCGs / Numismática)
- Direita: grade de itens
- Topo da direita: nome da coleção + busca + filtros Tenho / Falta / Troca
- Card: imagem, nome, código/SKU, botão Tenho

## Banco de dados - Fase 1 (só texto)
Tabela `items`:
- id (uuid)
- sku (único, ex: POK-ME01-001) - NUNCA MUDA
- colecao (ex: pokemon, cedula-estrangeira)
- nome
- edicao / ano / pais / denominacao (conforme coleção)
- descricao
- image_url (vazio no início)
- created_at

Tabela `user_collection` (depois):
- item_id
- status: tenho / falta / troca
- condicao / valor

## Imagens
- NÃO no Supabase. Só no Cloudflare R2.
- Formato: WebP
- Tamanho alvo: 15k - 30k por imagem
- TCGs: imagens públicas permitidas
- Moedas/Cédulas: só imagem própria ou com autorização
- Supabase guarda só o link

## Stack - Gratuito até onde der
- Frontend: React + Vite (já criado em meu-site)
- Banco: Supabase (free tier)
- Imagens: Cloudflare R2 (free tier)
- Hospedagem futura: Vercel / Netlify (free)

## GitHub - ONDE SALVA O PROGRESSO
- O código fica no VS Code, na pasta `meu-site`
- O GitHub Desktop é a cópia de segurança na nuvem
- REGRA OBRIGATÓRIA: Todo avanço tem que ser salvo no GitHub Desktop antes de fechar o PC. Sem isso, o trabalho se perde.
- Como salvar: abrir GitHub Desktop > ver as mudanças > escrever o que foi feito > clicar em Commit > clicar em Push origin

## Regras do projeto
1. Fazer 1 coleção funcionar 100% antes de adicionar a próxima
2. Nunca mudar SKU depois de criado
3. Nunca subir imagem sem comprimir para <30k
4. Não carregar catálogo inteiro de uma vez, carregar por edição/lote
5. Todo novo chat: colar este arquivo primeiro
6. Sempre salvar no GitHub antes de fechar o PC

## Status atual
- [x] Node + Vite + React instalados, site rodando em localhost:5173
- [x] PROJETO.md criado e atualizado com regra do GitHub
- [ ] Instalar e logar no GitHub Desktop
- [ ] Tela 1: Layout esquerda/direita com Pokémon
- [ ] Conectar Supabase
- [ ] Cadastro de itens por SKU
- [ ] Marcar Tenho / Falta